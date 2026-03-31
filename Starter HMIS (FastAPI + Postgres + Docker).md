# Starter HMIS (Deployable MVP)

This is a **starter HMIS backend** with:
- Encounter creation
- Hutchison clinical step capture
- Auto-billing event creation
- IAS/IFRS-style journal posting rules
- Dockerized deployment

---

## 1) Folder Structure

```text
starter-hmis/
  docker-compose.yml
  .env.example
  backend/
    Dockerfile
    requirements.txt
    app/
      __init__.py
      main.py
      db.py
      models.py
      schemas.py
      routes/
        encounters.py
        clinical_steps.py
        accounting.py
      services/
        pricing_engine.py
        posting_engine.py
```

---

## 2) Root Files

### `docker-compose.yml`
```yaml
version: "3.9"
services:
  db:
    image: postgres:16
    container_name: hmis_db
    environment:
      POSTGRES_USER: hmis
      POSTGRES_PASSWORD: hmis
      POSTGRES_DB: hmis
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  api:
    build: ./backend
    container_name: hmis_api
    environment:
      DATABASE_URL: postgresql://hmis:hmis@db:5432/hmis
    depends_on:
      - db
    ports:
      - "8000:8000"

volumes:
  pgdata:
```

### `.env.example`
```env
DATABASE_URL=postgresql://hmis:hmis@db:5432/hmis
```

---

## 3) Backend Files

### `backend/Dockerfile`
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app ./app

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### `backend/requirements.txt`
```txt
fastapi==0.115.0
uvicorn[standard]==0.30.6
sqlalchemy==2.0.35
psycopg2-binary==2.9.9
pydantic==2.9.2
```

### `backend/app/__init__.py`
```python
# empty file
```

### `backend/app/db.py`
```python
import os
from sqlalchemy import create_engine
from sqlalchemy.orm import declarative_base, sessionmaker

DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://hmis:hmis@db:5432/hmis")

engine = create_engine(DATABASE_URL, future=True)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine, future=True)
Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### `backend/app/models.py`
```python
import uuid
from datetime import datetime
from sqlalchemy import Column, String, DateTime, Numeric, Boolean, ForeignKey, JSON
from sqlalchemy.dialects.postgresql import UUID
from .db import Base

class Encounter(Base):
    __tablename__ = "encounters"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    patient_id = Column(UUID(as_uuid=True), nullable=False)
    provider_id = Column(UUID(as_uuid=True), nullable=False)
    payer_type = Column(String(20), nullable=False)  # self_pay, insurer, corporate, govt
    status = Column(String(20), default="open")
    started_at = Column(DateTime, default=datetime.utcnow)
    ended_at = Column(DateTime, nullable=True)

class ClinicalStep(Base):
    __tablename__ = "clinical_steps"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    encounter_id = Column(UUID(as_uuid=True), ForeignKey("encounters.id"), nullable=False)
    step_type = Column(String(40), nullable=False)   # history, exam, differential, investigation_lab, procedure_minor...
    complexity_level = Column(String(20), default="low")
    completed = Column(Boolean, default=True)
    created_at = Column(DateTime, default=datetime.utcnow)

class BillableEvent(Base):
    __tablename__ = "billable_events"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    encounter_id = Column(UUID(as_uuid=True), ForeignKey("encounters.id"), nullable=False)
    clinical_step_id = Column(UUID(as_uuid=True), ForeignKey("clinical_steps.id"), nullable=True)
    service_code = Column(String(30), nullable=False)
    amount = Column(Numeric(12,2), nullable=False)
    payer_type = Column(String(20), nullable=False)
    status = Column(String(20), default="captured")
    created_at = Column(DateTime, default=datetime.utcnow)

class JournalEntry(Base):
    __tablename__ = "journal_entries"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    event_ref = Column(UUID(as_uuid=True), nullable=False)
    debit_account = Column(String(20), nullable=False)
    credit_account = Column(String(20), nullable=False)
    amount = Column(Numeric(12,2), nullable=False)
    memo = Column(String(255), nullable=True)
    metadata_json = Column(JSON, nullable=True)
    created_at = Column(DateTime, default=datetime.utcnow)
```

### `backend/app/schemas.py`
```python
from uuid import UUID
from pydantic import BaseModel, Field

class EncounterCreate(BaseModel):
    patient_id: UUID
    provider_id: UUID
    payer_type: str = Field(pattern="^(self_pay|insurer|corporate|govt)$")

class ClinicalStepCreate(BaseModel):
    encounter_id: UUID
    step_type: str
    complexity_level: str = "low"
```

### `backend/app/services/pricing_engine.py`
```python
# Starter tariff map. Replace with DB-based payer contracts in production.
TARIFF = {
    ("history", "low"): ("OPD_HIST_L", 15.00),
    ("exam", "low"): ("OPD_EXAM_L", 20.00),
    ("differential", "medium"): ("OPD_MDM_M", 25.00),
    ("investigation_lab", "low"): ("LAB_BASIC", 30.00),
    ("procedure_minor", "medium"): ("PROC_MINOR", 120.00),
}

def get_tariff(step_type: str, complexity_level: str):
    return TARIFF.get((step_type, complexity_level), (None, 0.0))
```

### `backend/app/services/posting_engine.py`
```python
def resolve_debit_account(payer_type: str) -> str:
    return {
        "self_pay": "110000",   # Cash/Bank
        "insurer": "121000",    # AR - Insurer
        "corporate": "122000",  # AR - Corporate
        "govt": "123000",       # AR - Govt
    }.get(payer_type, "120000") # AR - Patients fallback

def resolve_credit_account(service_code: str) -> str:
    if service_code.startswith("LAB"):
        return "420100"  # Lab Revenue
    if service_code.startswith("PROC"):
        return "430100"  # Procedure Revenue
    return "410100"      # Consultation Revenue

def build_journal(payer_type: str, service_code: str, amount: float, event_ref, memo: str):
    return {
        "event_ref": event_ref,
        "debit_account": resolve_debit_account(payer_type),
        "credit_account": resolve_credit_account(service_code),
        "amount": amount,
        "memo": memo,
        "metadata_json": {"standard": "IFRS15", "recognition": "point_in_time"},
    }
```

### `backend/app/routes/encounters.py`
```python
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from ..db import get_db
from .. import models, schemas

router = APIRouter(prefix="/encounters", tags=["encounters"])

@router.post("")
def create_encounter(payload: schemas.EncounterCreate, db: Session = Depends(get_db)):
    e = models.Encounter(
        patient_id=payload.patient_id,
        provider_id=payload.provider_id,
        payer_type=payload.payer_type
    )
    db.add(e)
    db.commit()
    db.refresh(e)
    return e
```

### `backend/app/routes/clinical_steps.py`
```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from ..db import get_db
from .. import models, schemas
from ..services.pricing_engine import get_tariff
from ..services.posting_engine import build_journal

router = APIRouter(prefix="/clinical-steps", tags=["clinical-steps"])

@router.post("")
def create_clinical_step(payload: schemas.ClinicalStepCreate, db: Session = Depends(get_db)):
    encounter = db.get(models.Encounter, payload.encounter_id)
    if not encounter:
        raise HTTPException(status_code=404, detail="Encounter not found")

    step = models.ClinicalStep(
        encounter_id=payload.encounter_id,
        step_type=payload.step_type,
        complexity_level=payload.complexity_level,
        completed=True
    )
    db.add(step)
    db.flush()

    service_code, amount = get_tariff(payload.step_type, payload.complexity_level)

    if not service_code:
        db.commit()
        db.refresh(step)
        return {
            "step_id": str(step.id),
            "billable": False,
            "message": "Step stored; no tariff mapping found."
        }

    billable = models.BillableEvent(
        encounter_id=payload.encounter_id,
        clinical_step_id=step.id,
        service_code=service_code,
        amount=amount,
        payer_type=encounter.payer_type,
        status="captured"
    )
    db.add(billable)
    db.flush()

    journal_data = build_journal(
        payer_type=encounter.payer_type,
        service_code=service_code,
        amount=float(amount),
        event_ref=billable.id,
        memo="Auto-post from clinical step completion"
    )
    journal = models.JournalEntry(**journal_data)
    db.add(journal)

    db.commit()
    db.refresh(step)
    return {
        "step_id": str(step.id),
        "billable": True,
        "service_code": service_code,
        "amount": float(amount),
        "journal": {
            "debit": journal.debit_account,
            "credit": journal.credit_account
        }
    }
```

### `backend/app/routes/accounting.py`
```python
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from ..db import get_db
from .. import models

router = APIRouter(prefix="/accounting", tags=["accounting"])

@router.get("/journal-entries")
def list_journal_entries(db: Session = Depends(get_db)):
    entries = db.query(models.JournalEntry).order_by(models.JournalEntry.created_at.desc()).limit(200).all()
    return entries
```

### `backend/app/main.py`
```python
from fastapi import FastAPI
from .db import Base, engine
from .routes.encounters import router as encounters_router
from .routes.clinical_steps import router as clinical_steps_router
from .routes.accounting import router as accounting_router

app = FastAPI(title="Starter HMIS", version="1.0.0")

@app.on_event("startup")
def startup():
    Base.metadata.create_all(bind=engine)

@app.get("/health")
def health():
    return {"status": "ok"}

app.include_router(encounters_router)
app.include_router(clinical_steps_router)
app.include_router(accounting_router)
```

---

## 4) Run It

From project root:

```bash
docker compose up --build
```

Then open:
- API docs: `http://localhost:8000/docs`
- Health: `http://localhost:8000/health`

---

## 5) Quick Test Flow

1. `POST /encounters`
```json
{
  "patient_id": "11111111-1111-1111-1111-111111111111",
  "provider_id": "22222222-2222-2222-2222-222222222222",
  "payer_type": "insurer"
}
```

2. `POST /clinical-steps`
```json
{
  "encounter_id": "<encounter_id_from_step_1>",
  "step_type": "history",
  "complexity_level": "low"
}
```

3. `GET /accounting/journal-entries`

You should see auto-posting:
- Debit `121000` (AR-Insurer)
- Credit `410100` (Consult Revenue)

---

## 6) Important Production Upgrades (before real go-live)

- JWT auth + RBAC (Clinician, Biller, Finance, Admin)
- Audit trail on all create/update/delete
- Payer contract tables (instead of hardcoded tariffs)
- Claim lifecycle: submitted/approved/denied
- Denial/contra-revenue and ECL month-end jobs
- Encryption, backups, monitoring, DR, penetration testing
- Regulatory compliance validation in your country

---

If you want, next I can provide **Starter HMIS v2** with:
- Alembic migrations
- JWT login + role permissions
- insurer claim endpoint
- denial posting rules
- monthly ECL batch script
# Python test fixture

The Python corpus the repo-intel extractor is tested on. Data, not tools: `tests/repo-intel/fixtures/python-app.ground-truth.json` depends on it byte for byte.

Each `## <path>` section below is one source file; a heading naming several paths writes the same
file to each. `java scripts/GenerateScripts.java` (or the awk command in `start-here.md`) writes it
there, relative to the repository root, with LF line endings; the generated file is gitignored.

## tests/repo-intel/fixtures/python-app/acme/__init__.py

````python
"""Acme package root."""

PACKAGE_NAME = "acme"
````

## tests/repo-intel/fixtures/python-app/acme/api/routes.py

````python
from fastapi import APIRouter
from acme.service.case_service import CaseService

router = APIRouter()
service = CaseService()


@router.get("/cases/{id}")
def get_case(id: int):
    return service.get_case(id)


@router.post("/cases")
def create_case(title: str):
    return service.create_case(title)
````

## tests/repo-intel/fixtures/python-app/acme/model/case.py

````python
from dataclasses import dataclass
from enum import Enum

CASE_DEFAULT_PRIORITY = 1


class CaseStatus(Enum):
    OPEN = "open"
    CLOSED = "closed"
    PENDING = "pending"


@dataclass
class Case:
    id: int
    title: str
    status: CaseStatus = CaseStatus.OPEN

    def is_open(self) -> bool:
        return self.status == CaseStatus.OPEN

    @staticmethod
    def from_dict(data: dict) -> "Case":
        return Case(id=data["id"], title=data["title"])

    @classmethod
    def create_new(cls, title: str) -> "Case":
        return cls(id=0, title=title)
````

## tests/repo-intel/fixtures/python-app/acme/other/helper.py

````python
DEFAULT_PREFIX = "other"


def help_with(x):
    """Same basename as acme.util.helper — deliberate name collision trap."""
    return f"{DEFAULT_PREFIX}:{x}"
````

## tests/repo-intel/fixtures/python-app/acme/repo/case_repo.py

````python
from acme.model.case import Case, CaseStatus

MAX_BATCH = 100


class CaseRepository:
    def find_by_id(self, case_id: int):
        return Case(id=case_id, title="found", status=CaseStatus.OPEN)

    def save(self, case: Case) -> Case:
        return case

    def delete(self, case_id: int) -> None:
        pass
````

## tests/repo-intel/fixtures/python-app/acme/service/base.py

````python
SERVICE_VERSION = "1.0"


class BaseService:
    def __init__(self):
        self.ready = True

    def ping(self) -> str:
        return "ok"
````

## tests/repo-intel/fixtures/python-app/acme/service/case_service.py

````python
import logging
from acme.repo.case_repo import CaseRepository
from acme.model.case import Case, CaseStatus as Status
from ..util import helper
from .base import BaseService

LOG_LEVEL = "INFO"


def untyped_factory():
    """Returns an object with a .save method; type is opaque to a syntactic analyser."""
    return CaseRepository()


def format_id(value):
    """Module-level function deliberately shadowed in process_label."""
    return str(value)


def process_label(value):
    # Local shadows module-level format_id — call must not resolve to the function above.
    format_id = str
    return format_id(value)


class CaseService(BaseService):
    def __init__(self):
        super().__init__()
        self.repo = CaseRepository()

    def get_case(self, case_id: int):
        """Look up a case by id.

        Docstring trap — must NOT produce a CALLS edge:
        self.repo.delete(999)
        """
        # Comment trap — must NOT produce a CALLS edge: self.repo.delete(0)
        labeled = helper.help_with(case_id)
        _ = logging.getLogger(__name__)
        case = self.repo.find_by_id(case_id)

        # Unknown-type call: method name matches CaseRepository.save but type is unknown.
        mystery = untyped_factory()
        mystery.save(case)

        # Dynamic dispatch — must not produce a CALLS edge to CaseRepository.delete.
        getattr(self.repo, "delete")(case_id)

        return case

    def create_case(self, title: str) -> Case:
        case = Case.create_new(title)
        case.status = Status.OPEN
        return self.repo.save(case)
````

## tests/repo-intel/fixtures/python-app/acme/util/helper.py

````python
DEFAULT_PREFIX = "util"


def help_with(x):
    return f"{DEFAULT_PREFIX}:{x}"


def format_id(case_id: int) -> str:
    return str(case_id)
````

## tests/repo-intel/fixtures/python-app/tests/test_case_service.py

````python
from acme.service.case_service import CaseService


def test_get_case():
    svc = CaseService()
    result = svc.get_case(1)
    assert result is not None


def test_create_case():
    svc = CaseService()
    case = svc.create_case("demo")
    assert case.title == "demo"
````

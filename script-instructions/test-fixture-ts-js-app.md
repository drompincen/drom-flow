# TypeScript/JavaScript test fixture

The TypeScript/JavaScript corpus the repo-intel extractor is tested on. Data, not tools: `tests/repo-intel/fixtures/ts-js-app.ground-truth.json` depends on it byte for byte.

Each `## <path>` section below is one source file; a heading naming several paths writes the same
file to each. `java scripts/GenerateScripts.java` (or the awk command in `start-here.md`) writes it
there, relative to the repository root, with LF line endings; the generated file is gitignored.

## tests/repo-intel/fixtures/ts-js-app/src/api/routes.ts

````ts
import express from "express";
import { CaseService } from "../service/CaseService";

const router = express.Router();
const caseService = new CaseService();

router.get("/cases/:id", async (req, res) => {
  const item = await caseService.getCase(req.params.id);
  res.json(item ?? null);
});

router.post("/cases", (req, res) => {
  const { id, title } = req.body;
  const created = caseService.createCase(id, title);
  res.status(201).json(created);
});

export default router;
export { router };
````

## tests/repo-intel/fixtures/ts-js-app/src/index.ts

````ts
import router from "./api/routes";
import { CaseService } from "./service/CaseService";
import { format as utilFormat } from "./util/helper";
export { CaseStatus } from "./model/Case";
export type { Case, CaseId } from "./model/Case";

/** App entry: re-exports and wires CaseService. */
export function createApp(): { router: typeof router; service: CaseService } {
  const service = new CaseService();
  void utilFormat("boot");
  return { router, service };
}

export default createApp;
````

## tests/repo-intel/fixtures/ts-js-app/src/legacy/legacyClient.js

````js
/**
 * Plain JavaScript CommonJS client — syntax only, never executed.
 */
const path = require("path");

function loadLegacyConfig(baseDir) {
  return path.join(baseDir, "legacy.json");
}

function describeLegacy() {
  return "legacy-client";
}

module.exports = {
  loadLegacyConfig,
  describeLegacy,
};
````

## tests/repo-intel/fixtures/ts-js-app/src/model/Case.ts

````ts
/** Case domain model: interface, type alias, and enum. */

export enum CaseStatus {
  Open = "open",
  Closed = "closed",
  Pending = "pending",
}

export interface Case {
  id: string;
  title: string;
  status: CaseStatus;
}

export type CaseId = string;

/** Second top-level `Case` symbol lives in helper (const) — same simple name trap. */
export const CASE_DEFAULT_TITLE = "untitled";
````

## tests/repo-intel/fixtures/ts-js-app/src/other/helper.ts

````ts
/**
 * SAME basename as util/helper.ts — deliberate trap.
 * CaseService must NOT resolve format() to this file.
 */

export function format(value: string): string {
  return `[other] ${value}`;
}

export function unusedOther(): string {
  return "other";
}
````

## tests/repo-intel/fixtures/ts-js-app/src/repo/caseRepo.ts

````ts
import type { Case } from "../model/Case";
import { CaseStatus } from "../model/Case";

const store = new Map<string, Case>();

export function findById(id: string): Case | undefined {
  return store.get(id);
}

export function save(item: Case): Case {
  store.set(item.id, item);
  return item;
}

export function create(id: string, title: string): Case {
  const item: Case = { id, title, status: CaseStatus.Open };
  return save(item);
}

export async function findByIdAsync(id: string): Promise<Case | undefined> {
  return findById(id);
}
````

## tests/repo-intel/fixtures/ts-js-app/src/service/BaseService.ts

````ts
/** Base class for domain services. */

export class BaseService {
  protected serviceName: string;

  constructor(name: string) {
    this.serviceName = name;
  }

  getName(): string {
    return this.serviceName;
  }

  protected log(message: string): void {
    // intentional no-op for fixture
    void message;
  }
}
````

## tests/repo-intel/fixtures/ts-js-app/src/service/CaseService.ts

````ts
import { BaseService } from "./BaseService";
import * as repo from "../repo/caseRepo";
import { format, padId } from "../util/helper";
import type { Case } from "../model/Case";
import { CaseStatus } from "../model/Case";

/**
 * CaseService extends BaseService and calls caseRepo + util/helper.
 * Deliberate traps: other/helper.format, any-typed method, comment/template calls.
 */
export class CaseService extends BaseService {
  constructor() {
    super("CaseService");
  }

  async getCase(id: string): Promise<Case | undefined> {
    this.log(format(padId(id)));
    // format() here resolves to util/helper, NOT other/helper
    return repo.findByIdAsync(id);
  }

  createCase(id: string, title: string): Case {
    const created = repo.create(id, title);
    return repo.save({ ...created, status: CaseStatus.Open });
  }

  /** Method that a naive extractor might link from `any` callers — trap target. */
  ghostMethod(): string {
    return "ghost";
  }

  trapAnyCall(dyn: any): void {
    // call on `any` — must NOT resolve to CaseService.ghostMethod or repo methods
    dyn.ghostMethod();
    dyn.findById("x");
  }

  commentAndTemplateTraps(): void {
    // repo.findById("comment-trap")
    /* repo.save({ id: "block", title: "t", status: CaseStatus.Open }) */
    const _s = `never call repo.findByIdAsync("${"tpl"}")`;
    void _s;
  }
}
````

## tests/repo-intel/fixtures/ts-js-app/src/util/helper.ts

````ts
/** Utility helpers used by CaseService. */

export function format(value: string): string {
  return `[fmt] ${value}`;
}

export function padId(id: string): string {
  return id.padStart(8, "0");
}

export const Case = "util-case-const";

/** Exported arrow-function const (required construct). */
export const toUpper = (s: string): string => s.toUpperCase();
````

## tests/repo-intel/fixtures/ts-js-app/tests/CaseService.test.ts

````ts
import { CaseService } from "../src/service/CaseService";
import { CaseStatus } from "../src/model/Case";

describe("CaseService", () => {
  it("creates and retrieves a case", async () => {
    const svc = new CaseService();
    const created = svc.createCase("1", "demo");
    expect(created.status).toBe(CaseStatus.Open);
    const found = await svc.getCase("1");
    expect(found?.title).toBe("demo");
  });

  it("exposes service name from base", () => {
    const svc = new CaseService();
    expect(svc.getName()).toBe("CaseService");
  });
});
````

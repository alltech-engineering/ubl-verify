# ubl-verify

UBL 2.5 two-phase validation test suite — downloaded from the [OASIS UBL 2.5 validation environment](https://docs.oasis-open.org/ubl/cs01-UBL-2.5/val/).

Self-contained. Just needs Java. Validates any UBL 2.5 XML document against its XSD schema and the UBL Default Data Type Qualification (DTQ) rules.

## What's inside

```
├── validate.sh              Two-phase validation runner
├── test.sh                  Smoke test: 4 sample Order documents
├── testsamples.sh           Full sweep: all 101 UBL document types
├── w3cschema.sh             Phase 1 helper — XSD structural validation
├── xslt2.sh                 Phase 2 helper — XSLT value/code validation
├── catalog.xml              XML catalog mapping namespace URIs → local XSDs
├── UBL-DefaultDTQ-2.5.xsl   Main UBL value validation stylesheet (1.2 MB)
├── testSVRL4UBLerrors.xsl   SVRL error extraction for human-readable output
├── saxon9he.jar             Saxon HE 9 XSLT processor (5 MB)
├── xjparse.jar              Xerces-based XSD validator
├── lib/                     Java dependencies (Xerces, commons-*, resolver)
├── xsd/
│   ├── common/              Shared UBL schemas (CBC, CAC, signatures, etc.)
│   └── maindoc/             All 101 UBL document schemas
├── notices-saxon9he/        Saxon license notices
├── notices-xjparse/         xjparse license notices
└── order-test-*.xml         Sample test documents (good, bad-syntax, bad-model, bad-code)
```

## Requirements

Java 8+ on PATH. Check with:

```sh
java -version
```

## Quick start

Run the smoke test:

```sh
sh test.sh
```

Expected output: 4 documents validated. 3 fail (by design), 1 passes.

```
order-test-bad-syntax.xml  → Phase 1 FAIL (malformed XML)
order-test-bad-model.xml   → Phase 1 FAIL (invalid element in XSD sequence)
order-test-bad-code.xml    → Phase 2 FAIL (code list violation: invalid ChannelCode)
order-test-good.xml        → PASS (both phases clean)
```

## Validate your own document

```sh
sh validate.sh xsd/maindoc/UBL-Invoice-2.5.xsd my-invoice.xml
```

Replace `UBL-Invoice-2.5.xsd` with the appropriate schema for your document type. All 101 document schemas are in `xsd/maindoc/`.

## Validation pipeline

Two-phase:

1. **XSD structural validation** — `w3cschema.sh` runs `xjparse.jar` (Xerces) against the document's schema. Catches malformed XML, missing/out-of-order elements, wrong data types.
2. **XSLT value validation** — `xslt2.sh` runs `saxon9he.jar` with `UBL-DefaultDTQ-2.5.xsl` over the document. Catches code list violations, cross-field constraints, business rule violations.

If both phases pass, the document is valid UBL 2.5.

## Direct individual phase usage

```sh
# Phase 1 only: XSD validation
sh w3cschema.sh xsd/maindoc/UBL-Order-2.5.xsd my-order.xml

# Phase 2 only: XSLT value validation (skip XSD)
sh xslt2.sh my-order.xml UBL-DefaultDTQ-2.5.xsl output.svrl.xml
```

## Updating from OASIS

The source is at:
- Validation suite: https://docs.oasis-open.org/ubl/cs01-UBL-2.5/val/
- XSD schemas: https://docs.oasis-open.org/ubl/cs01-UBL-2.5/xsd/

To update, re-download from those URLs and regenerate `catalog.xml` (maps namespace URIs to local XSD paths under `xsd/`).

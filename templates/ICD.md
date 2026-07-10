# Interface Control Document (ICD): [Project Name]

**ICD Version:** 1.0
**Last Updated:** [date]
**Applies To:** [Software module] ↔ [PLC/controller model + program]

> Rule: if code and this document ever disagree, stop and flag it. Never guess an offset, type, or bit meaning — update this document and the controller/PLC side together.

## Controller / Hardware Checklist (verify before coding against this ICD)

1. [e.g., DB created, "Optimized block access" disabled if addressing by absolute offset]
2. [e.g., PUT/GET or equivalent remote access permission enabled]
3. [Any other prerequisite specific to the controller/protocol]
4. [Connection test command/script — link to it]

## Data Layout

| Offset/Address | Name | Type | Endianness | Owned By | Meaning / Units |
|----------------|------|------|------------|----------|------------------|
|                |      |      |            |          |                  |

**Ownership rule:** each address/byte is written by exactly one side (controller OR software, never both) to avoid read-modify-write races. Note the split explicitly:
- Written ONLY by [controller]: [offsets]
- Written ONLY by [software]: [offsets]

## Handshake Sequence

```
[Side A]: [action]                    → [signal]
[Side B]: [reaction]                  → [signal]
...
```

## Watchdogs / Timeouts

- If [heartbeat/status] does not change for > [X]s → [failure response]
- If [expected response] not set within [X]s of [trigger] → [timeout response]

## Value Tables / Mappings

[e.g., bit-to-output mapping, position tables, enum meanings — anything a reader needs to decode a raw value]

## Protocol Notes

- [Byte order, max value ranges, units, any protocol-specific quirks]
- [If address numbering must change, note what stays stable and what doesn't]

## Change Log

| Version | Date | Change | Updated On Controller Side? |
|---------|------|--------|------------------------------|
| 1.0     |      | Initial version | |

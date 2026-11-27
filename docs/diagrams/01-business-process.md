# 01 — Business process (As-Is / To-Be)

devtools-status-web คือหน้า status แบบ demo ที่แสดงบริการตัวอย่าง 3 รายการ (Website, API, Job queue) จากข้อมูลที่เขียนไว้ในโค้ด ไม่มีการตรวจสอบจริงหรือช่องทางแจ้งเตือน ผู้ใช้คือผู้เยี่ยมชม portfolio และ `/api/mcp` ให้ agent อ่านข้อมูลตัวอย่างชุดเดียวกัน

Last reviewed: 2026-11-28 · commit `1cccb9d`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  OWNER["owner แก้ lib/status.ts (SAMPLE + updatedAt)"] --> TEST["tests/status.test.ts pin fingerprint: แก้ค่าโดยไม่เปลี่ยน updatedAt = test fail"]
  TEST --> MAIN["push main + CI"]
  MAIN --> DEPLOY["Vercel Git deploy (PRODUCT.md: เชื่อมแล้ว)"]
  VISITOR["ผู้เยี่ยมชม"] --> PAGE["/ : ตารางบริการ, สรุป operational, incident log ว่าง, advisory ตัวอย่าง"]
  PAGE --> SAMPLE[("SAMPLE ใน lib/status.ts (ไม่มี live probe)")]
  AGENT["MCP client"] --> MCP["POST /api/mcp : get_all, get_by_id, search"]
  MCP --> SAMPLE
  MCP -->|"tool/method ไม่รู้จัก, id ไม่มี, query ไม่ใช่ string"| ERR["JSON-RPC error 400"]
  MCP -->|"JSON เสีย"| PERR["Parse error 400"]
  PAGE -->|"error ฝั่ง browser/server"| SENTRY["Sentry (errors only, scrub PII) ถ้ามี DSN"]
  VISITOR --> MORE["/more-projects : redirect ถาวรไป bookchaowalit.com"]
```

Sources: `lib/status.ts`, `app/page.tsx`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `next.config.ts`, `tests/status.test.ts`, `PRODUCT.md`

หมายเหตุจากโค้ด: ตัวเลข uptime, "Updated" และ advisory เป็นข้อมูลตัวอย่างคงที่ (ไม่ใช่การวัดจริง); การตั้งค่า Vercel ตรวจจากโค้ดไม่ได้ [ต้องยืนยัน]

## To-Be (ไม่มี)

ไม่มี To-Be ที่เขียนไว้ (`PRODUCT.md` ระบุชัดว่าไม่มี live monitoring หรือ notification channel และไม่ใช่เป้าหมายที่เขียนไว้)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | ไม่มี To-Be ที่เขียนไว้ (ตอนนี้เป็น demo ข้อมูลตัวอย่าง) → owner กำหนดว่าจะคงเป็น demo หรือทำ monitoring จริง | decide | owner | `PRODUCT.md` §What does not work |

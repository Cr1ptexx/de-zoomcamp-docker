# Module 1 Project — Dockerized Taxi Ingestion Pipeline

โปรเจกต์เล็กๆ ของผมสำหรับ module 1: เอาสิ่งที่ทำใน notebook มาทำเป็น pipeline ที่สั่งคำสั่งเดียวแล้วรันได้ทั้งระบบ

```
docker compose up -d        → เปิด Postgres + pgAdmin
docker compose run ingest   → ดึง CSV จาก internet แล้ว ingest ทีละ chunk
```

## โครงสร้าง

```
module1-project/
├── notebooks/            # notebook ที่ใช้สำรวจข้อมูลก่อนเขียน script
├── pipeline/             # ingest_data.py (script ingest ที่รับ argument ได้)
├── sql/                  # queries.sql ตอบคำถามจากข้อมูล
├── Dockerfile            # (ยังไม่สร้าง) image สำหรับรัน ingest
├── docker-compose.yml    # (ยังไม่สร้าง) postgres + pgadmin + ingest
└── README.md
```

## Checklist

ทำไปพร้อมกับเรียน ติ๊กเมื่อเสร็จแต่ละขั้น แล้ว commit ทีละขั้น

- [ ] **Ingest script** — แปลงโค้ด chunk ingestion จาก notebook เป็น `pipeline/ingest_data.py` รับ URL, ชื่อตาราง, chunksize, ข้อมูล DB ผ่าน argument
- [ ] **Dockerfile** — COPY `pyproject.toml` + `uv.lock` ก่อนโค้ด เพื่อใช้ layer cache
- [ ] **docker-compose** — postgres, pgadmin, ingest อยู่ network เดียวกัน คุยกันผ่านชื่อ service แทน `localhost` และเก็บข้อมูลใน volume
- [ ] **ข้อมูลเพิ่มเติม** — นอกจาก yellow taxi ลองเพิ่ม green taxi หรือ taxi zone lookup
- [ ] **SQL analysis** — เขียน `sql/queries.sql` ตอบคำถามที่ผมอยากรู้ และจดคำตอบไว้ด้านล่าง

## คำถามที่อยากรู้จากข้อมูล

| คำถาม | คำตอบ |
|---|---|
| _(เติมเอง)_ | |

## สิ่งที่ได้เรียนรู้ระหว่างทำ

_(เติมระหว่างทำ)_

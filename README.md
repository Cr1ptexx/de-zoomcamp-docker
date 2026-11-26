# de-zoomcamp-docker

Workshop Codespaces — บันทึกการเรียน Data Engineering Zoomcamp ส่วน Docker + Postgres + Data Ingestion

---

## สิ่งที่ผมได้เรียนรู้

### 1. Docker layer caching — ทำไมต้อง COPY `pyproject.toml` กับ `uv.lock` ก่อนโค้ด

การที่เรา `COPY` แรกระบุเฉพาะไฟล์ที่ไม่ค่อยมีการเปลี่ยนแปลง (`pyproject.toml`, `uv.lock`) แล้วค่อยติดตั้ง dependency มันดีกว่า เพราะ Docker build ทีละ layer จากบนลงล่าง ถ้า layer ไหนเปลี่ยน ทุกอย่างด้านล่างจะถูก build ใหม่หมด

ดังนั้นต้องเรียงจาก **เปลี่ยนน้อย → เปลี่ยนบ่อย** ส่วนที่อยู่ด้านล่างจาก COPY นั้นจะได้ไม่ต้องถูก build ใหม่บ่อยๆ แก้โค้ดแค่บรรทัดเดียวก็ไม่ต้องรอลง library ใหม่ทั้งหมด

```dockerfile
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-install-project   # ช้า แต่ถูก cache ไว้

COPY . .                                     # โค้ดเปลี่ยนบ่อย เลยไว้ทีหลัง
RUN uv sync --frozen
```

> cache ช่วยให้ **build เร็วขึ้น** ไม่ได้ทำให้โปรแกรมตอนรันเร็วขึ้น

### 2. Docker run / container / volume

- `docker run` 1 ครั้ง = เปิด container ใหม่จาก image 1 ตัว
- `-it` = interactive + terminal ใช้เมื่ออยากเข้าไปพิมพ์คำสั่งใน container
- ถ้าไม่ใส่ `--rm` พอรันเสร็จ container จะไม่ถูกลบ แค่ค้างอยู่ในสถานะ `Exited`
- `test:pandas` คือ `ชื่อ image:tag` ส่วน argument ที่ต่อท้าย (เช่น `10`) จะถูกส่งให้โปรแกรมใน container

### 3. สร้าง Postgres database ของตัวเองด้วย Docker

```bash
docker run -it --rm \
  -e POSTGRES_USER="root" \
  -e POSTGRES_PASSWORD="root" \
  -e POSTGRES_DB="ny_taxi" \
  -v ny_taxi_postgres_data:/var/lib/postgresql \
  -p 5432:5432 \
  postgres:18
```

คำสั่งนี้ไม่ได้โหลด dataset มาให้ แต่เป็นการสร้าง database Postgres ของตัวเองขึ้นมา (ตอนแรกยังว่างอยู่) ข้อมูลถูกเก็บไว้ใน **volume** ที่ Docker จัดการให้ ไม่ได้อยู่ใน container เพราะงั้นถึงลบ container ทิ้ง ข้อมูลก็ยังอยู่

### 4. Ingest ข้อมูลจาก CSV เข้า Postgres

บทนี้สอนวิธี ingest ข้อมูลจาก CSV เข้าไปใน database ที่เราสร้างขึ้นจาก unit ก่อน โดย load มาจาก internet ได้เลยผ่าน `pd.read_csv()` ที่ pandas จัดการให้ (ดาวน์โหลด + แตกไฟล์ `.gz` ให้เอง)

นอกจากนี้ยังเสนอวิธี ingest แบบ **chunk** คือทยอยใส่ข้อมูล iterate ไปเรื่อยๆ ทีละ 100,000 แถว แทนการโหลดทั้งไฟล์ (~1.37 ล้านแถว) เข้าหน่วยความจำทีเดียว โดยมีเงื่อนไขว่า:

1. **ก้อนแรกต้องสร้างตารางขึ้นมาก่อน** ด้วย `head(0)` (เหลือแค่หัวคอลัมน์ ไม่มีข้อมูล) และใช้ `if_exists="replace"` คือถ้ามีตารางเก่าอยู่แล้ว ให้แทนที่ไปได้เลย
2. **พอสร้างเสร็จก็ทยอย insert data เข้าไป** ด้วย `if_exists="append"` ทุกก้อน (รวมก้อนแรกด้วย)

> `replace` ใช้แค่ตอนสร้างตาราง ถ้าใช้ตอน insert ทุกก้อน จะเหลือแค่ก้อนสุดท้าย

```python
from tqdm.auto import tqdm

df_iter = pd.read_csv(
    prefix + 'yellow_tripdata_2021-01.csv.gz',
    dtype=dtype,
    parse_dates=parse_dates,
    iterator=True,
    chunksize=100000
)

first = True
for df_chunk in tqdm(df_iter):
    if first:
        df_chunk.head(0).to_sql(name="yellow_taxi_data", con=engine, if_exists="replace")
        first = False
    df_chunk.to_sql(name="yellow_taxi_data", con=engine, if_exists="append")
```

#### อีกแบบ: ใช้ `next()`

ก็คือทำกรณีที่เป็น iterator รอบแรกไว้ก่อนเลย แล้วเริ่ม iterate หลังจากนั้น

```python
first_chunk = next(df_iter)   # first_chunk เก็บก้อนแรกไว้

first_chunk.head(0).to_sql(name="yellow_taxi_data", con=engine, if_exists="replace")
first_chunk.to_sql(name="yellow_taxi_data", con=engine, if_exists="append")

for df_chunk in df_iter:      # for จะเริ่มจากก้อนที่ 2 เอง เพราะ iterator จำตำแหน่งไว้
    df_chunk.to_sql(name="yellow_taxi_data", con=engine, if_exists="append")
```

`next(df_iter)` คือการหยิบก้อนถัดไปออกมา 1 ก้อน ก้อนนั้นไม่หาย เพราะถูกเก็บไว้ในตัวแปร `first_chunk` แล้ว

---

## Flow โดยรวม

```
① เตรียม env (uv + pyproject.toml / uv.lock)
② เปิด Postgres ด้วย docker run
③ สำรวจข้อมูลใน Jupyter (head / dtypes / shape)
④ ตั้งค่า dtype, parse_dates, engine
⑤ Ingest ทีละ chunk ลง Postgres
⑥ ตรวจผล: SELECT COUNT(*) FROM yellow_taxi_data
```

## วิธีรัน

```bash
uv sync
uv run jupyter notebook
```

> ถ้า notebook ขึ้น `No module named 'pandas'` ให้เช็ค `sys.executable` ว่าใช้ `.venv` ของโปรเจกต์อยู่ไหม แล้วรัน `uv add pandas` ใน environment เดียวกับ Jupyter จากนั้น Restart Kernel

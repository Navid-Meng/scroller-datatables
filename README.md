# FastAPI + DataTables Scroller Demo

This repo shows how to use the **DataTables Scroller Extension** with a **FastAPI** backend for smooth virtual scrolling of large datasets.

## Run

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open: **[http://127.0.0.1:8000/static/index.html](http://127.0.0.1:8000/static/index.html)**

## API

`GET /data?start=0&length=10` → returns paginated JSON for DataTables.

---

<p align="center" style="font-family: 'Brush Script MT', cursive; font-size: 28px; color: red; opacity: 0.5;">
    CODERISTIC
</p>
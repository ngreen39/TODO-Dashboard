# Todo List Manager & Business Intelligence Prototype

A small full-stack data project: a REST API stores tasks in a MySQL database, and a Jupyter notebook pulls that data back out to answer simple business questions with charts.

<p>
  <img src="https://img.shields.io/badge/FastAPI-7B2FF7?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLAlchemy-7B2FF7?style=flat-square" />
  <img src="https://img.shields.io/badge/MySQL-7B2FF7?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/pandas-2ECC71?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/seaborn-2ECC71?style=flat-square" />
</p>

---

## What it does

| Piece | File | What it does |
|:--|:--|:--|
| API | `main.py` | Create, read, update, delete, and filter tasks (by priority or category) |
| Database model | `models.py`, `database.py` | `personal_todo` table: task, due date, priority, category, created and completed timestamps |
| Sample data | `populate_todos.py` | Loads 100 random tasks so there is something to analyze |
| Analytics | `dashboard.ipynb` | Counts and charts tasks by category, priority, and due month |

## 📊 Dashboard preview

<p>
  <img src="holder" width="48%" />
  <img src="holder" width="40%" />
</p>
<p>
  <img src="holder" width="48%" />
  <img src="holder" width="48%" />
</p>

## Run it yourself

```bash
pip install fastapi uvicorn sqlalchemy pymysql pandas seaborn matplotlib jupyter
```

1. Create a MySQL database called `TodoDB` and put your connection details in `config.py`.
2. Load sample tasks: `python populate_todos.py`
3. Start the API: `uvicorn main:app --reload`, then open http://127.0.0.1:8000/docs to try every endpoint.
4. Open `dashboard.ipynb` and run all cells to build the charts.

## Next steps

- Move database settings into environment variables
- Add a completed vs. pending view once tasks are marked complete
- Turn the notebook charts into a Tableau or Power BI dashboard

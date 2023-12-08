## `.env` file

```bash
SDO_EMAIL=<user-email>
```



#### SDO Data

```bash
PYTHONPATH="." python helio_tools/_src/data/sdo/base.py --start-date 2023-1-1 --end-date 2023-1-15 --n-workers=24 --base-path=<path-to-data>
```
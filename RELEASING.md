# Releasing the CSD webapp

```shell
git clone https://github.com/clld/csd
cd csd
pip install -e .[test]
```

```shell
pytest
```

Store the tested requirements:
```shell
pip freeze > requirements.txt
```

Store a db dump:
```shell
pg_dump -xO --compress gzip:9 csd > csd.sql.gz
```


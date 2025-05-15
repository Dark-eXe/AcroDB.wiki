Welcome to the AcroDB wiki!

## File Directory Structure

```
AcroDB
├── demo
│   ├── basic_query.ipynb
│   ├── chat_query.ipynb
│   └── chat_query.py
├── src
│   ├── AcroDB
│   │   ├── AcroDB.py
│   │   ├── ChatCache.py
│   │   ├── ChatDB.py
│   │   └── prompts
│   │       └── main.txt
│   ├── backend
│   │   ├── api
│   │   │   └── routes.py
│   │   ├── core
│   │   │   ├── cache.py
│   │   │   ├── config.py
│   │   │   ├── rate_limit.py
│   │   │   └── session.py
│   │   ├── main.py
│   │   ├── models
│   │   │   └── request.py
│   │   └── services
│   │       └── query_handler.py
│   └── react-app
│       ├── package.json
│       └── src
│           ├── App.css
│           └── App.js
└── tests
    ├── conftest.py
    └── test_AcroDB.py
```

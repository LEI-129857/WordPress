# WordPress — Ficha Laboratorial n.º 6

Aplicação multi-contentor (WordPress, MySQL e PhpMyAdmin) configurada com Docker Compose para a UC de Engenharia de Software (ISCTE-IUL).

## Estrutura do Repositório

```text
WordPress/
├── docker-compose.yml
├── db/
│   └── backup.sql      # Dump da base de dados WordPress
├── wp-content/         # Temas, plugins e uploads
└── README.md
```

## Acessos e Credenciais

| Serviço | URL / Porta | Utilizador | Password | Root Password |
| :--- | :--- | :--- | :--- | :-- |
| **WordPress (Site)** | `http://localhost` (porta `80`) | — | — | — |
| **WordPress (`wp-admin`)** | `http://localhost/wp-admin/` (porta `80`) | `Rui` | `OnqYTi90b**griPHL5` | — |
| **PhpMyAdmin** | `http://localhost:8081/` (porta `8081`) | `wp_user` | `wp_password` | `antonio2` |


| Serviço | URL / Porta | Utilizador | Password |
| :--- | :--- | :--- | :--- |
| **WordPress (Site)** | `http://localhost` (porta `80`) | — | — |
| **WordPress (`wp-admin`)** | `http://localhost/wp-admin/` (porta `80`) | `<USER_WP_ADMIN>` | `<PASS_WP_ADMIN>` |
| **PhpMyAdmin** | `http://localhost:8081/` (porta `8081`) | `root` | `<MYSQL_ROOT_PASSWORD>` |

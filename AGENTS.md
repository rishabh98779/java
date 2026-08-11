# Repository Memory

## Project: Java Textbook Authoring

This workspace produces university-level Java textbooks as self-contained HTML.

### Current Work
- **Unit 3 — GUI and Database Connectivity** (`unit3-textbook.html`, ~270KB, ~5270 lines)
  - 30 chapters + cover + clickable TOC + 2 Parts (JDBC, Spring Boot Basics)
  - Hinglish explanations, English technical terms
  - Self-contained HTML with embedded CSS, print CSS, syntax highlighting
  - Pedagogical style: Concept → Architecture → Visualization → Database → Code → Line-by-Line → Execution Flow → Dry Run → Debugging → Practice → Viva → Exam

### Syllabus Covered
- **Part A (JDBC):** JDBC, architecture, connectivity, Connection, Statement, PreparedStatement, ResultSet, CRUD, JDBC problems, SQL injection, transactions, try-with-resources
- **Part B (Spring Boot):** annotations, JDBC vs Spring JDBC, XML/schema/namespace, pom.xml/Maven, JdbcTemplate, DataSource/DriverManagerDataSource, Beans vs POJO, Spring vs Spring Boot, DI

### Conventions Used
- `studentdb.student(id, name, age, cgpa)` as running example throughout
- Callout types: intuition, happening, db, jdbc, spring, code, linebyline, dryrun, mistake, exam, viva, practice
- ASCII diagrams in `<pre class="ascii">`
- Database state tables in `<table class="db-state">`
- Comparison tables in `<table class="cmp">`
- Q&A in collapsible `<details>` blocks
- Code with manual syntax highlighting via `<span class="k|s|n|t|c">`

### Build Notes
- File built by appending chapter HTML chunks (file_editor create + cat append) — reliable pattern for large documents
- Heredoc (`<<EOF`) in terminal was unreliable for large content; prefer file_editor + cat
- TOC `href` anchors must match chapter `id` attributes exactly — always verify with grep/python after restructuring

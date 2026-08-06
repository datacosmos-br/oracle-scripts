# Triagem SonarCloud — datacosmos-br/oracle-scripts

Gerado do dump da plataforma SonarCloud (2026-08-06).

Bead: `ai-hub-31k0.4`

## Resumo

**361 issues** — BLOCKER 0, CRITICAL 9, MAJOR 283, MINOR 69
Tipos: VULNERABILITY 4, BUG 0, CODE_SMELL 357 · **Debt total: 1279min**

| regra | issues |
|---|---|
| `shelldre:S7682` | 188 |
| `shelldre:S7679` | 60 |
| `shelldre:S1192` | 59 |
| `shelldre:S1066` | 14 |
| `shelldre:S7677` | 10 |
| `shelldre:S1481` | 10 |
| `shelldre:S131` | 9 |
| `shelldre:S7684` | 6 |
| `shell:S6506` | 4 |
| `shelldre:S7688` | 1 |

## Como usar

Cada issue traz a **mensagem do SonarQube** (descreve o problema e o impacto), o **código real** (linha `>>>`), o tipo e o effort estimado.
**Decisão**: `corrigir` / `falso-positivo` (marcar na plataforma com justificativa) / `risco-aceito`. Ordem: BLOCKER → CRITICAL → VULNERABILITY → MAJOR. CODE_SMELL em volume pede correção de padrão.

## Issues

### 1 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `examples/example_oracle_check.sh:105` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      101  # Get overall instance state
      102  state="$(oracle_instance_get_state)"
      103  log "Instance state: ${state}"
      104  
>>>   105  case "${state}" in
      106      DOWN)
      107          log "Instance is DOWN - not running"
      108          log "To start: sqlplus / as sysdba; startup;"
      109          ;;
```

**Decisão**: 

### 2 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `examples/example_rman_catalog.sh:80` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
       76  
       77  if [[ -z "${DBID}" ]]; then
       78      detected_dbid="$(oracle_rman_detect_dbid "${AUTO}")"
       79      rc=$?
>>>    80      case ${rc} in
       81          0) DBID="${detected_dbid}"; log "Auto-detected DBID: ${DBID}" ;;
       82          1) die "No DBID found in autobackup files" ;;
       83          2) die "Multiple DBIDs found - set DBID explicitly" ;;
       84      esac
```

**Decisão**: 

### 3 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `install.sh:275` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      271      # Check dependencies
      272      check_dependencies
      273  
      274      # Execute action
>>>   275      case "${action}" in
      276          install)
      277              if [[ -z "${version}" ]]; then
      278                  version=$(get_latest_version)
      279              fi
```

**Decisão**: 

### 4 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/oracle_rman.sh:198` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      194  
      195      local backupset_count=0 datafile_copy_count=0 archivelog_count=0 backup_redolog_count=0
      196  
      197      while IFS='|' read -r label count; do
>>>   198          case "${label}" in
      199              BACKUPSET_COUNT)      backupset_count="${count//[^0-9]/}" ;;
      200              DATAFILE_COPY_COUNT)  datafile_copy_count="${count//[^0-9]/}" ;;
      201              ARCHIVELOG_COUNT)     archivelog_count="${count//[^0-9]/}" ;;
      202              BACKUP_REDOLOG_COUNT) backup_redolog_count="${count//[^0-9]/}" ;;
```

**Decisão**: 

### 5 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/oracle_rman.sh:274` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      270  
      271      local df_count=0 tf_count=0 rl_count=0
      272  
      273      while IFS='|' read -r id path thread || [[ -n "${id}" ]]; do
>>>   274          case "${id}" in
      275              "--DATAFILES--") section="DF"; continue ;;
      276              "--TEMPFILES--") section="TF"; continue ;;
      277              "--REDO--")      section="RL"; continue ;;
      278          esac
```

**Decisão**: 

### 6 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/oracle_rman.sh:536` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      532      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      533      
      534      local df=0 tf=0 rl=0
      535      for key in "${_RMAN_TRANS_KEYS[@]}"; do
>>>   536          case "${_RMAN_TRANS_TYPE[$key]}" in
      537              "DF") ((df++)) || true ;;
      538              "TF") ((tf++)) || true ;;
      539              "RL") ((rl++)) || true ;;
      540          esac
```

**Decisão**: 

### 7 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `lib/oracle_rman.sh:597` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
      593      window_data=$(echo "${window_data}" | grep -E '^(BKP_WINDOW|ARCH_WINDOW)\|' || true)
      594  
      595      local bkp_min="" bkp_max="" arch_min="" arch_max=""
      596      while IFS='|' read -r label min_time max_time; do
>>>   597          case "${label}" in
      598              BKP_WINDOW)  bkp_min="${min_time}"; bkp_max="${max_time}" ;;
      599              ARCH_WINDOW) arch_min="${min_time}"; arch_max="${max_time}" ;;
      600          esac
      601      done <<< "${window_data}"
```

**Decisão**: 

### 8 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `tests/test_oracle.sh:26` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
       22  # Parse arguments
       23  # Used in conditional tests below
       24  export USE_FIXTURES=0
       25  for arg in "$@"; do
>>>    26      case "${arg}" in
       27          --fixtures) USE_FIXTURES=1 ;;
       28      esac
       29  done
       30  
```

**Decisão**: 

### 9 · 🟠 CRITICAL · CODE_SMELL · `shelldre:S131`
**Local**: `tests/test_report.sh:23` · **Effort**: 5min

> Add a default case (*) to handle unexpected values.

```bash
       19  
       20  # Parse arguments
       21  USE_FIXTURES=0
       22  for arg in "$@"; do
>>>    23      case "${arg}" in
       24          --fixtures) USE_FIXTURES=1 ;;
       25      esac
       26  done
       27  
```

**Decisão**: 

### 10 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7688`
**Local**: `analyze_log.sh:13` · **Effort**: 2min

> Use '[[' instead of '[' for conditional tests. The '[[' construct is safer and more feature-rich.

```bash
        9  analyze_import_log() {
       10      local log_file="${1?ERROR: analyze_import_log requires log_file}"
       11      local parfile_name="${2?ERROR: analyze_import_log requires parfile_name}"
       12  
>>>    13      if [ ! -f "${log_file}" ]; then
       14          echo "ERROR|${parfile_name}|Log não encontrado"
       15          return 1
       16      fi
       17  
```

**Decisão**: 

### 11 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `analyze_log.sh:14` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
       10      local log_file="${1?ERROR: analyze_import_log requires log_file}"
       11      local parfile_name="${2?ERROR: analyze_import_log requires parfile_name}"
       12  
       13      if [ ! -f "${log_file}" ]; then
>>>    14          echo "ERROR|${parfile_name}|Log não encontrado"
       15          return 1
       16      fi
       17  
       18      # Extrai informações do log
```

**Decisão**: 

### 12 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:67` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
       63  }
       64  
       65  get_latest_version() {
       66      local version
>>>    67      version=$(curl -fsSL "https://api.github.com/repos/${REPO}/releases/latest" 2>/dev/null | \
       68                grep '"tag_name"' | sed -E 's/.*"v?([^"]+)".*/\1/' || echo "")
       69  
       70      if [[ -z "${version}" ]]; then
       71          # Fallback: get from main branch VERSION file
```

**Decisão**: 

### 13 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:72` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
       68                grep '"tag_name"' | sed -E 's/.*"v?([^"]+)".*/\1/' || echo "")
       69  
       70      if [[ -z "${version}" ]]; then
       71          # Fallback: get from main branch VERSION file
>>>    72          version=$(curl -fsSL "https://raw.githubusercontent.com/${REPO}/main/VERSION" 2>/dev/null || echo "0.1.0")
       73      fi
       74      echo "${version}"
       75  }
       76  
```

**Decisão**: 

### 14 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:110` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      106      # Try release tarball first
      107      url="https://github.com/${REPO}/archive/refs/tags/v${version}.tar.gz"
      108      log_info "Downloading ${NAME} v${version}..."
      109  
>>>   110      if ! curl -fsSL "${url}" -o "${dest}" 2>/dev/null; then
      111          # Fallback: download from main branch
      112          url="https://github.com/${REPO}/archive/refs/heads/main.tar.gz"
      113          log_warn "Release not found, downloading from main branch..."
      114          if ! curl -fsSL "${url}" -o "${dest}"; then
```

**Decisão**: 

### 15 · 🟡 MAJOR · VULNERABILITY · `shell:S6506`
**Local**: `install.sh:114` · **Effort**: 30min

> Not enforcing HTTPS here might allow for redirections to insecure websites. Make sure it is safe here.

```bash
      110      if ! curl -fsSL "${url}" -o "${dest}" 2>/dev/null; then
      111          # Fallback: download from main branch
      112          url="https://github.com/${REPO}/archive/refs/heads/main.tar.gz"
      113          log_warn "Release not found, downloading from main branch..."
>>>   114          if ! curl -fsSL "${url}" -o "${dest}"; then
      115              log_error "Failed to download ${NAME}"
      116              exit 1
      117          fi
      118      fi
```

**Decisão**: 

### 16 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `install.sh:242` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      238      local version=""
      239  
      240      # Parse arguments
      241      while [[ $# -gt 0 ]]; do
>>>   242          case "$1" in
      243              --upgrade)
      244                  action="upgrade"
      245                  shift
      246                  ;;
```

**Decisão**: 

### 17 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `install.sh:264` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      260                  usage
      261                  exit 0
      262                  ;;
      263              *)
>>>   264                  log_error "Unknown option: $1"
      265                  usage
      266                  exit 1
      267                  ;;
      268          esac
```

**Decisão**: 

### 18 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `keyring.sh:307` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      303      local quiet=0
      304  
      305      # Parse global options
      306      while [[ $# -gt 0 ]]; do
>>>   307          case "$1" in
      308              -h|--help|help)
      309                  usage
      310                  exit 0
      311                  ;;
```

**Decisão**: 

### 19 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `keyring.sh:323` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      319                  export LOG_LEVEL="error"
      320                  shift
      321                  ;;
      322              -*)
>>>   323                  echo "Unknown option: $1" >&2
      324                  usage
      325                  exit 1
      326                  ;;
      327              *)
```

**Decisão**: 

### 20 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:64` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       60  #===============================================================================
       61  
       62  # config_load - Load key=value configuration file
       63  # Usage: config_load "/etc/myapp/config.conf"
>>>    64  config_load() {
       65      local config_file="$1"
       66      local respect_env="${2:-0}"  # If 1, don't override existing env vars
       67      [[ -f "${config_file}" ]] || die "Config not found: ${config_file}"
       68  
```

**Decisão**: 

### 21 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:99` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       95  }
       96  
       97  # config_load_with_defaults - Load config with defaults validation
       98  # Usage: config_load_with_defaults "/path/config.conf" "VAR1=default1" "VAR2=default2"
>>>    99  config_load_with_defaults() {
      100      local config_file="$1"; shift
      101  
      102      # Set defaults first
      103      local kv key val
```

**Decisão**: 

### 22 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:116` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      112  }
      113  
      114  # runtime_require_vars - Validate required variables are set
      115  # Usage: runtime_require_vars "DB_USER" "DB_PASSWORD" "DB_HOST"
>>>   116  runtime_require_vars() {
      117      local var
      118      for var in "$@"; do
      119          [[ -n "${!var:-}" ]] || die "Required variable not set: ${var}"
      120      done
```

**Decisão**: 

### 23 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:125` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      121  }
      122  
      123  # runtime_set_default - Set variable if not already set
      124  # Usage: runtime_set_default "VAR" "default_value"
>>>   125  runtime_set_default() {
      126      local var="$1" default="$2"
      127      [[ -z "${!var:-}" ]] && export "${var}=${default}" || true
      128  }
      129  
```

**Decisão**: 

### 24 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:137` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      133  
      134  # config_load_hierarchical - Load configuration hierarchically
      135  # Usage: config_load_hierarchical "app_name" ["/etc/app.conf"] ["./config/app.conf"]
      136  # Order: defaults -> global -> local -> env vars (env vars have final precedence)
>>>   137  config_load_hierarchical() {
      138      local app_name="$1"
      139      local global_config="${2:-/etc/${app_name}.conf}"
      140      local local_config="${3:-./config/${app_name}.conf}"
      141      
```

**Decisão**: 

### 25 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:229` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      225  }
      226  
      227  # config_load_with_profile - Load config with automatic profile detection
      228  # Usage: config_load_with_profile "app_name" "/path/to/config"
>>>   229  config_load_with_profile() {
      230      local app_name="$1"
      231      local config_base="${2:-./config}"
      232      
      233      # Detect profile
```

**Decisão**: 

### 26 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:251` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      247  
      248  # config_register_schema - Register schema for a configuration variable
      249  # Usage: config_register_schema "VAR_NAME" "type" "required" "default" "allowed_values"
      250  # Types: string, int, uint, bool, enum, path, url
>>>   251  config_register_schema() {
      252      local _schema_var="$1"
      253      local _schema_type="$2"
      254      local _schema_required="${3:-0}"
      255      local _schema_default="${4:-}"
```

**Decisão**: 

### 27 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:361` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      357  #===============================================================================
      358  
      359  # config_print - Print configuration variables
      360  # Usage: config_print "DB_USER" "DB_HOST" "DB_PORT"
>>>   361  config_print() {
      362      echo
      363      echo "==================== Configuration ===================="
      364      local var
      365      for var in "$@"; do
```

**Decisão**: 

### 28 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:376` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      372  }
      373  
      374  # config_log_loaded - Log all loaded configuration files
      375  # Usage: config_log_loaded
>>>   376  config_log_loaded() {
      377      if [[ ${#CONFIG_LOADED_FILES[@]} -gt 0 ]]; then
      378          log "Configuration files loaded:"
      379          local file
      380          for file in "${CONFIG_LOADED_FILES[@]}"; do
```

**Decisão**: 

### 29 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:390` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      386  }
      387  
      388  # config_print_sources - Print source of each configuration variable
      389  # Usage: config_print_sources "VAR1" "VAR2"
>>>   390  config_print_sources() {
      391      echo
      392      echo "==================== Config Sources ===================="
      393      local var
      394      for var in "$@"; do
```

**Decisão**: 

### 30 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:403` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      399  }
      400  
      401  # config_print_schema - Print registered schema
      402  # Usage: config_print_schema
>>>   403  config_print_schema() {
      404      echo
      405      echo "==================== Config Schema ===================="
      406      local var
      407      for var in "${!CONFIG_SCHEMA[@]}"; do
```

**Decisão**: 

### 31 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:433` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      429  # SECTION 6: Environment Detection (Backward Compatible)
      430  #===============================================================================
      431  
      432  # runtime_detect_script_dir - Get directory of calling script
>>>   433  runtime_detect_script_dir() {
      434      cd "$(dirname "${BASH_SOURCE[1]}")" && pwd
      435  }
      436  
      437  # runtime_detect_project_root - Find project root (looks for marker files)
```

**Decisão**: 

### 32 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/config.sh:457` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      453  # SECTION 7: Legacy Functions (Backward Compatible)
      454  #===============================================================================
      455  
      456  # runtime_export_vars - Export variables to environment
>>>   457  runtime_export_vars() {
      458      local kv key val
      459      for kv in "$@"; do
      460          key="${kv%%=*}"
      461          val="${kv#*=}"
```

**Decisão**: 

### 33 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/config.sh:492` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      488  
      489      # 1. Check for Oracle Wallet
      490      local wallet_dir="${WALLET_BASE:-$HOME/.wallets}/${env}"
      491      if type -t oracle_sql_wallet_exists &>/dev/null && oracle_sql_wallet_exists "${wallet_dir}"; then
>>>   492          if type -t oracle_sql_set_wallet_connection &>/dev/null; then
      493              local tns="${DB_TNS_ALIAS:-${env}}"
      494              oracle_sql_set_wallet_connection "${tns}" "${wallet_dir}"
      495              source="wallet"
      496              log_success "Credentials loaded from wallet: ${wallet_dir}"
```

**Decisão**: 

### 34 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/config.sh:506` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      502      # 2. Try keyring
      503      if type -t keyring_is_open &>/dev/null; then
      504          # Try to open keyring if not already open
      505          if ! keyring_is_open; then
>>>   506              if type -t keyring_open &>/dev/null; then
      507                  log_debug "Attempting to open keyring..."
      508                  keyring_open 2>/dev/null || true
      509              fi
      510          fi
```

**Decisão**: 

### 35 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/config.sh:513` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      509              fi
      510          fi
      511  
      512          if keyring_is_open; then
>>>   513              if type -t keyring_env_export &>/dev/null; then
      514                  if keyring_env_export "${env}" 2>/dev/null; then
      515                      source="keyring"
      516                      log_success "Credentials loaded from keyring: ${env}"
      517                      report_track_item "ok" "Credentials" "keyring (${env})"
```

**Decisão**: 

### 36 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/config.sh:514` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      510          fi
      511  
      512          if keyring_is_open; then
      513              if type -t keyring_env_export &>/dev/null; then
>>>   514                  if keyring_env_export "${env}" 2>/dev/null; then
      515                      source="keyring"
      516                      log_success "Credentials loaded from keyring: ${env}"
      517                      report_track_item "ok" "Credentials" "keyring (${env})"
      518                      return 0
```

**Decisão**: 

### 37 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:59` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       55  declare -A CORE_MODULE_LOADED
       56  
       57  # core_register_module - Register a module in the system
       58  # Usage: core_register_module "name" "file.sh" "dep1" "dep2" ...
>>>    59  core_register_module() {
       60      local name="$1"
       61      local file="$2"
       62      shift 2
       63      local deps="$*"
```

**Decisão**: 

### 38 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:142` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      138  }
      139  
      140  # core_require - Ensure module(s) are loaded (idempotent)
      141  # Usage: core_require "module1" "module2" ...
>>>   142  core_require() {
      143      local mod
      144      for mod in "$@"; do
      145          core_load_module_internal "${mod}"
      146      done
```

**Decisão**: 

### 39 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:151` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      147  }
      148  
      149  # core_list_modules - List all registered modules
      150  # Usage: core_list_modules
>>>   151  core_list_modules() {
      152      local name
      153      local sorted_names
      154      # Sort module names first, then output each module with its dependencies grouped together
      155      readarray -t sorted_names < <(printf '%s\n' "${!CORE_MODULES[@]}" | sort)
```

**Decisão**: 

### 40 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:268` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      264  }
      265  
      266  # core_get_loaded_modules - Get list of currently loaded modules
      267  # Usage: core_get_loaded_modules
>>>   268  core_get_loaded_modules() {
      269      local name
      270      for name in "${!CORE_MODULE_LOADED[@]}"; do
      271          [[ "${CORE_MODULE_LOADED["${name}"]:-0}" -eq 1 ]] && echo "${name}"
      272      done | sort
```

**Decisão**: 

### 41 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/core.sh:296` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      292  #   --no-queue-init        Skip queue initialization
      293  #   --no-session-init      Skip session initialization
      294  #   --no-log-init          Skip log initialization
      295  #   --no-config-init       Skip configuration loading
>>>   296  core_setup_all() {
      297      local logdir="" logbase="script" session_dir="" session_prefix="session"
      298      local queue_max=4 enable_err_trap=0 validate_config=0
      299      local config_profile="" config_base="./config" config_app="migration"
      300      local init_queue=1 init_session=1 init_log=1 init_config=1
```

**Decisão**: 

### 42 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/core.sh:304` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      300      local init_queue=1 init_session=1 init_log=1 init_config=1
      301  
      302      # Parse arguments
      303      while [[ $# -gt 0 ]]; do
>>>   304          case "$1" in
      305              --logdir)
      306                  logdir="$2"
      307                  shift 2
      308                  ;;
```

**Decisão**: 

### 43 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/core.sh:362` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      358                  init_config=0
      359                  shift
      360                  ;;
      361              *)
>>>   362                  warn "Opcao desconhecida: $1"
      363                  shift
      364                  ;;
      365          esac
      366      done
```

**Decisão**: 

### 44 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:87` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       83  
       84  # _keyring_derive_key - Derive encryption key from master password
       85  # Usage: _keyring_derive_key "password" "salt"
       86  # Returns: Base64 encoded key via stdout
>>>    87  _keyring_derive_key() {
       88      local password="$1" salt="$2"
       89      # Use PBKDF2-like derivation via openssl
       90      echo -n "${password}${salt}" | openssl dgst -sha256 -binary | base64
       91  }
```

**Decisão**: 

### 45 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:96` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       92  
       93  # _keyring_encrypt - Encrypt data with AES-256-CBC
       94  # Usage: echo "data" | _keyring_encrypt "key"
       95  # Returns: Base64 encoded encrypted data via stdout
>>>    96  _keyring_encrypt() {
       97      local key="$1"
       98      openssl enc -aes-256-cbc -pbkdf2 -iter 100000 -salt -base64 -pass "pass:${key}"
       99  }
      100  
```

**Decisão**: 

### 46 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:104` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      100  
      101  # _keyring_decrypt - Decrypt data with AES-256-CBC
      102  # Usage: echo "encrypted_base64" | _keyring_decrypt "key"
      103  # Returns: Decrypted data via stdout
>>>   104  _keyring_decrypt() {
      105      local key="$1"
      106      openssl enc -aes-256-cbc -pbkdf2 -iter 100000 -d -base64 -pass "pass:${key}" 2>/dev/null
      107  }
      108  
```

**Decisão**: 

### 47 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:112` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      108  
      109  # _keyring_encrypt_value - Encrypt a single value
      110  # Usage: _keyring_encrypt_value "value"
      111  # Returns: Base64 encoded encrypted value
>>>   112  _keyring_encrypt_value() {
      113      local value="$1"
      114      echo -n "${value}" | _keyring_encrypt "${_KEYRING_MASTER_KEY}"
      115  }
      116  
```

**Decisão**: 

### 48 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:120` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      116  
      117  # _keyring_decrypt_value - Decrypt a single value
      118  # Usage: _keyring_decrypt_value "encrypted_base64"
      119  # Returns: Decrypted value
>>>   120  _keyring_decrypt_value() {
      121      local encrypted="$1"
      122      echo "${encrypted}" | _keyring_decrypt "${_KEYRING_MASTER_KEY}"
      123  }
      124  
```

**Decisão**: 

### 49 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:256` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      252  }
      253  
      254  # keyring_close - Close keyring and clear from memory
      255  # Usage: keyring_close
>>>   256  keyring_close() {
      257      _KEYRING_DATA=""
      258      _KEYRING_MASTER_KEY=""
      259      _KEYRING_OPEN=0
      260      log_debug "Keyring closed"
```

**Decisão**: 

### 50 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:266` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      262  
      263  # keyring_is_open - Check if keyring is open
      264  # Usage: keyring_is_open && echo "open"
      265  # Returns: 0 if open, 1 if closed
>>>   266  keyring_is_open() {
      267      [[ ${_KEYRING_OPEN} -eq 1 ]]
      268  }
      269  
      270  # keyring_save - Save keyring to file
```

**Decisão**: 

### 51 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/keyring.sh:450` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      446      rt_assert_nonempty "env_name" "${env_name}"
      447  
      448      if ! keyring_is_open; then
      449          # Try to open
>>>   450          if ! keyring_open; then
      451              return 1
      452          fi
      453      fi
      454  
```

**Decisão**: 

### 52 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:489` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      485  
      486  # keyring_prompt_secret - Prompt for secret (does not echo, ignores AUTO_YES)
      487  # Usage: keyring_prompt_secret "varname" "prompt"
      488  # Returns: Sets variable with name $varname
>>>   489  keyring_prompt_secret() {
      490      local varname="$1" prompt="$2"
      491  
      492      # ALWAYS prompt for secrets, even with AUTO_YES
      493      echo -n "${prompt}: " >&2
```

**Decisão**: 

### 53 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:504` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      500  
      501  # keyring_prompt_value - Prompt for value with default
      502  # Usage: keyring_prompt_value "varname" "prompt" ["default"]
      503  # Returns: Sets variable with name $varname
>>>   504  keyring_prompt_value() {
      505      local varname="$1" prompt="$2" default="${3:-}"
      506  
      507      if [[ -n "${default}" ]]; then
      508          echo -n "${prompt} [${default}]: " >&2
```

**Decisão**: 

### 54 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:549` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      545  # SECTION 5: Report Integration (Graceful NO-OP)
      546  #===============================================================================
      547  
      548  # Wrapper functions that gracefully handle missing report.sh
>>>   549  report_track_step() {
      550      type -t report_step &>/dev/null && report_step "$@" || true
      551  }
      552  
      553  report_track_item() {
```

**Decisão**: 

### 55 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:553` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      549  report_track_step() {
      550      type -t report_step &>/dev/null && report_step "$@" || true
      551  }
      552  
>>>   553  report_track_item() {
      554      type -t report_item &>/dev/null && report_item "$@" || true
      555  }
      556  
      557  report_track_metric() {
```

**Decisão**: 

### 56 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/keyring.sh:557` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      553  report_track_item() {
      554      type -t report_item &>/dev/null && report_item "$@" || true
      555  }
      556  
>>>   557  report_track_metric() {
      558      type -t report_metric &>/dev/null && report_metric "$@" || true
      559  }
      560  
      561  #===============================================================================
```

**Decisão**: 

### 57 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:93` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       89  #===============================================================================
       90  
       91  # oracle_load_module - Load additional Oracle module
       92  # Usage: oracle_load_module "datapump" "rman" "oci"
>>>    93  oracle_load_module() {
       94      local module
       95      for module in "$@"; do
       96          local module_name="oracle_${module}"
       97          local module_file="${_ORACLE_LIB_DIR}/oracle_${module}.sh"
```

**Decisão**: 

### 58 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:114` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      110  }
      111  
      112  # oracle_require - Ensure Oracle module(s) are loaded
      113  # Usage: oracle_require "datapump" "rman"
>>>   114  oracle_require() {
      115      oracle_load_module "$@"
      116  }
      117  
      118  #===============================================================================
```

**Decisão**: 

### 59 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:132` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      128  #   --require-sid       Require ORACLE_SID to be set
      129  #   --require-sqlplus   Require sqlplus binary
      130  #   --require-rman      Require rman binary
      131  #   --require-datapump  Require impdp/expdp binaries
>>>   132  oracle_init() {
      133      # Delegate to oracle_env_init
      134      oracle_env_init "$@"
      135  }
      136  
```

**Decisão**: 

### 60 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:154` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      150  #   --oracle-require-sid  Require ORACLE_SID
      151  #   --oracle-require-sql  Require sqlplus
      152  #   --oracle-require-rman Require rman
      153  #   --oracle-require-datapump Require impdp/expdp
>>>   154  oracle_setup() {
      155      # Delegate to oracle_env_setup
      156      oracle_env_setup "$@"
      157  }
      158  
```

**Decisão**: 

### 61 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:165` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      161  #===============================================================================
      162  
      163  # oracle_print_info - Print comprehensive Oracle environment information
      164  # Usage: oracle_print_info
>>>   165  oracle_print_info() {
      166      echo
      167      echo "========================================================================"
      168      echo "                    ORACLE ENVIRONMENT INFORMATION"
      169      echo "========================================================================"
```

**Decisão**: 

### 62 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:192` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      188  }
      189  
      190  # oracle_get_info - Get Oracle environment as associative array
      191  # Usage: eval "$(oracle_get_info)"
>>>   192  oracle_get_info() {
      193      oracle_env_get_info
      194  }
      195  
      196  #===============================================================================
```

**Decisão**: 

### 63 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:202` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      198  #===============================================================================
      199  
      200  # oracle_validate - Validate Oracle environment
      201  # Usage: oracle_validate [options]
>>>   202  oracle_validate() {
      203      oracle_env_validate "$@"
      204  }
      205  
      206  # oracle_switch_sid - Switch to different SID
```

**Decisão**: 

### 64 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:208` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      204  }
      205  
      206  # oracle_switch_sid - Switch to different SID
      207  # Usage: oracle_switch_sid "NEWSID"
>>>   208  oracle_switch_sid() {
      209      oracle_env_switch_sid "$@"
      210  }
      211  
      212  # oracle_use_home - Set ORACLE_HOME
```

**Decisão**: 

### 65 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:214` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      210  }
      211  
      212  # oracle_use_home - Set ORACLE_HOME
      213  # Usage: oracle_use_home "/path/to/oracle/home"
>>>   214  oracle_use_home() {
      215      oracle_env_use_home "$@"
      216  }
      217  
      218  #===============================================================================
```

**Decisão**: 

### 66 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:224` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      220  #===============================================================================
      221  
      222  # oracle_list_loaded - List all loaded Oracle modules
      223  # Usage: oracle_list_loaded
>>>   224  oracle_list_loaded() {
      225      echo "Loaded Oracle modules:"
      226      [[ -n "${__ORACLE_CORE_LOADED:-}" ]] && echo "  - oracle_core"
      227      [[ -n "${__ORACLE_ENV_LOADED:-}" ]] && echo "  - oracle_env"
      228      [[ -n "${__ORACLE_CONFIG_LOADED:-}" ]] && echo "  - oracle_config"
```

**Decisão**: 

### 67 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle.sh:239` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      235  }
      236  
      237  # oracle_version - Print Oracle module versions
      238  # Usage: oracle_version
>>>   239  oracle_version() {
      240      echo "Oracle Modules v2.0.0"
      241      echo "  oracle.sh         : 2.0.0 (Unified loader)"
      242      echo "  oracle_core.sh    : 1.0.0 (Base functionality)"
      243      echo "  oracle_env.sh     : 1.0.0 (Environment management)"
```

**Decisão**: 

### 68 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_cluster.sh:143` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      139  }
      140  
      141  # oracle_cluster_is_available - Check if cluster commands are available
      142  # Usage: if oracle_cluster_is_available; then ...
>>>   143  oracle_cluster_is_available() {
      144      oracle_cluster_detect
      145  }
      146  
      147  # oracle_cluster_get_srvctl - Get path to srvctl binary
```

**Decisão**: 

### 69 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_cluster.sh:149` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      145  }
      146  
      147  # oracle_cluster_get_srvctl - Get path to srvctl binary
      148  # Usage: SRVCTL=$(oracle_cluster_get_srvctl)
>>>   149  oracle_cluster_get_srvctl() {
      150      oracle_core_get_binary srvctl
      151  }
      152  
      153  # oracle_cluster_get_crsctl - Get path to crsctl binary
```

**Decisão**: 

### 70 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_cluster.sh:155` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      151  }
      152  
      153  # oracle_cluster_get_crsctl - Get path to crsctl binary
      154  # Usage: CRSCTL=$(oracle_cluster_get_crsctl)
>>>   155  oracle_cluster_get_crsctl() {
      156      oracle_core_get_binary crsctl
      157  }
      158  
      159  #===============================================================================
```

**Decisão**: 

### 71 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:197` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      193          local srvctl_path output
      194          srvctl_path="$(oracle_cluster_get_srvctl)"
      195  
      196          if [[ -n "${srvctl_path}" ]]; then
>>>   197              if runtime_capture output "${srvctl_path}" config database -d "${db_unique_name}" 2>/dev/null; then
      198                  if [[ "${output}" == *"Instance"* ]] && [[ "${output}" == *","* ]]; then
      199                      _ORACLE_CLUSTER_IS_RAC="1"
      200                      log_debug "[RAC] Database ${db_unique_name} is RAC (multiple instances)"
      201                      report_track_item "ok" "RAC Detection" "Multiple instances via srvctl"
```

**Decisão**: 

### 72 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:198` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      194          srvctl_path="$(oracle_cluster_get_srvctl)"
      195  
      196          if [[ -n "${srvctl_path}" ]]; then
      197              if runtime_capture output "${srvctl_path}" config database -d "${db_unique_name}" 2>/dev/null; then
>>>   198                  if [[ "${output}" == *"Instance"* ]] && [[ "${output}" == *","* ]]; then
      199                      _ORACLE_CLUSTER_IS_RAC="1"
      200                      log_debug "[RAC] Database ${db_unique_name} is RAC (multiple instances)"
      201                      report_track_item "ok" "RAC Detection" "Multiple instances via srvctl"
      202                      report_track_step_done 0 "RAC database detected"
```

**Decisão**: 

### 73 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:212` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      208      fi
      209  
      210      # Try to query v$instance if oracle_sql is available
      211      if declare -f oracle_sql_sysdba_query >/dev/null 2>&1; then
>>>   212          if ! oracle_core_skip_oracle_cmds; then
      213              local cluster_db
      214              cluster_db="$(oracle_sql_sysdba_query "SELECT VALUE FROM V\$PARAMETER WHERE NAME='cluster_database';" 2>/dev/null | tr -d '[:space:]')"
      215  
      216              if [[ "${cluster_db}" == "TRUE" ]]; then
```

**Decisão**: 

### 74 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_cluster.sh:237` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      233  }
      234  
      235  # oracle_cluster_clear_cache - Clear detection cache
      236  # Usage: oracle_cluster_clear_cache
>>>   237  oracle_cluster_clear_cache() {
      238      _ORACLE_CLUSTER_DETECTED=""
      239      _ORACLE_CLUSTER_IS_RAC=""
      240      log_debug "[CLUSTER] Cache cleared"
      241  }
```

**Decisão**: 

### 75 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:259` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      255      local olsnodes_path output
      256      olsnodes_path="$(oracle_core_find_binary olsnodes)"
      257      
      258      if [[ -n "${olsnodes_path}" ]]; then
>>>   259          if runtime_capture output "${olsnodes_path}" 2>/dev/null; then
      260              echo "${output}"
      261              return 0
      262          fi
      263      fi
```

**Decisão**: 

### 76 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:270` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      266      local crsctl_path
      267      crsctl_path="$(oracle_cluster_get_crsctl)"
      268      
      269      if [[ -n "${crsctl_path}" ]]; then
>>>   270          if runtime_capture output "${crsctl_path}" stat res -t 2>/dev/null; then
      271              echo "${output}" | awk '/^ora\.[^.]+\.vip$/ {gsub(/^ora\./,""); gsub(/\.vip$/,""); print}'
      272              return 0
      273          fi
      274      fi
```

**Decisão**: 

### 77 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_cluster.sh:363` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      359      local srvctl_path output
      360      srvctl_path="$(oracle_cluster_get_srvctl)"
      361      
      362      if [[ -n "${srvctl_path}" ]]; then
>>>   363          if runtime_capture output "${srvctl_path}" config database -d "${db_name}" 2>/dev/null; then
      364              # Extract instance names from "Database instances:" line
      365              echo "${output}" | awk '/^Database instances:/ {gsub(/^Database instances: /,""); gsub(/,/,"\n"); print}'
      366              return 0
      367          fi
```

**Decisão**: 

### 78 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_cluster.sh:388` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      384      shift 2
      385      local start_option="open"
      386      
      387      while [[ $# -gt 0 ]]; do
>>>   388          case "$1" in
      389              -o|--option) start_option="$2"; shift 2 ;;
      390              *) shift ;;
      391          esac
      392      done
```

**Decisão**: 

### 79 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_cluster.sh:423` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      419      shift 2
      420      local stop_option="immediate"
      421      
      422      while [[ $# -gt 0 ]]; do
>>>   423          case "$1" in
      424              -o|--option) stop_option="$2"; shift 2 ;;
      425              *) shift ;;
      426          esac
      427      done
```

**Decisão**: 

### 80 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_cluster.sh:461` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      457      shift
      458      local start_option="open"
      459      
      460      while [[ $# -gt 0 ]]; do
>>>   461          case "$1" in
      462              -o|--option) start_option="$2"; shift 2 ;;
      463              *) shift ;;
      464          esac
      465      done
```

**Decisão**: 

### 81 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_cluster.sh:494` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      490      shift
      491      local stop_option="immediate"
      492      
      493      while [[ $# -gt 0 ]]; do
>>>   494          case "$1" in
      495              -o|--option) stop_option="$2"; shift 2 ;;
      496              *) shift ;;
      497          esac
      498      done
```

**Decisão**: 

### 82 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_cluster.sh:543` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      539  }
      540  
      541  # oracle_cluster_print_info - Print cluster information
      542  # Usage: oracle_cluster_print_info
>>>   543  oracle_cluster_print_info() {
      544      echo
      545      echo "==================== Cluster Information ===================="
      546      
      547      if oracle_cluster_detect; then
```

**Decisão**: 

### 83 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:84` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       80  
       81  # oracle_config_validate_mem_value - Validate memory value format
       82  # Usage: oracle_config_validate_mem_value "4G"
       83  # Valid formats: 4G, 4096M, 4194304K, 4294967296 (bytes)
>>>    84  oracle_config_validate_mem_value() {
       85      local val="$1"
       86      if [[ ! "${val}" =~ ^[0-9]+[GMKgmk]?$ ]]; then
       87          die "Formato de memoria invalido: ${val} (use: 4G, 4096M, 4294967296)"
       88      fi
```

**Decisão**: 

### 84 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:93` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       89  }
       90  
       91  # oracle_config_mem_to_bytes - Convert memory value to bytes
       92  # Usage: bytes=$(oracle_config_mem_to_bytes "4G")
>>>    93  oracle_config_mem_to_bytes() {
       94      local val="$1"
       95      local num="${val%[GMKgmk]}"
       96      local unit="${val: -1}"
       97      
```

**Decisão**: 

### 85 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:108` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      104  }
      105  
      106  # oracle_config_bytes_to_human - Convert bytes to human readable
      107  # Usage: human=$(oracle_config_bytes_to_human 4294967296)
>>>   108  oracle_config_bytes_to_human() {
      109      local bytes="$1"
      110      local gb=$((bytes / 1024 / 1024 / 1024))
      111      local mb=$((bytes / 1024 / 1024))
      112      
```

**Decisão**: 

### 86 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:203` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      199      printf "%sG %sG\n" "${sga_gb}" "${pga_gb}"
      200  }
      201  
      202  # Alias for backward compatibility
>>>   203  calc_sga_pga() { oracle_config_calc_memory "$@"; }
      204  
      205  #===============================================================================
      206  # SECTION 3: Filesystem Operations
      207  #===============================================================================
```

**Decisão**: 

### 87 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:301` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      297      fi
      298  }
      299  
      300  # Alias for backward compatibility
>>>   301  oracle_space_check() { oracle_config_space_check "$@"; }
      302  
      303  #===============================================================================
      304  # SECTION 4: Path Management
      305  #===============================================================================
```

**Decisão**: 

### 88 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:317` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      313  #   data_dg        - Data diskgroup (for ASM) or data directory path (for FS) (default: "+DATA" for ASM)
      314  #   fra_dg         - FRA diskgroup (for ASM) or FRA directory path (for FS) (default: "+RECO" for ASM)
      315  #   output_prefix  - Optional prefix for output variables (default: "" - sets ADMIN_DIR, DATA_DIR, etc.)
      316  # Sets (or exports with prefix): ADMIN_DIR, DATA_DIR, FRA_DIR, CONTROL_DIR
>>>   317  oracle_config_resolve_paths() {
      318      local dest_type="$1" dest_base="$2" db_unique_name="$3"
      319      local data_dg="${4:-+DATA}" fra_dg="${5:-+RECO}"
      320      local prefix="${6:-}"
      321  
```

**Decisão**: 

### 89 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:388` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      384      report_track_metric "config_paths_resolved" "1" "set"
      385  }
      386  
      387  # Alias for backward compatibility
>>>   388  oracle_resolve_dest_paths() { oracle_config_resolve_paths "$@"; }
      389  
      390  # oracle_config_create_dirs - Create required directories for database
      391  # Usage: oracle_config_create_dirs [admin_dir] [data_dir] [fra_dir] [control_dir]
      392  # Note: Uses global variables if parameters not provided
```

**Decisão**: 

### 90 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:393` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      389  
      390  # oracle_config_create_dirs - Create required directories for database
      391  # Usage: oracle_config_create_dirs [admin_dir] [data_dir] [fra_dir] [control_dir]
      392  # Note: Uses global variables if parameters not provided
>>>   393  oracle_config_create_dirs() {
      394      local admin_dir="${1:-${ADMIN_DIR:-}}"
      395      local data_dir="${2:-${DATA_DIR:-}}"
      396      local fra_dir="${3:-${FRA_DIR:-}}"
      397      local control_dir="${4:-${CONTROL_DIR:-}}"
```

**Decisão**: 

### 91 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:429` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      425  
      426  # oracle_config_pfile_parse_param - Extract any parameter from PFILE
      427  # Usage: value=$(oracle_config_pfile_parse_param "/tmp/init.ora" "sga_target")
      428  # Note: All log output goes to stderr to keep stdout clean for return value
>>>   429  oracle_config_pfile_parse_param() {
      430      local pfile="$1" param="$2"
      431      
      432      rt_assert_file_exists "pfile" "${pfile}"
      433      rt_assert_nonempty "param" "${param}"
```

**Decisão**: 

### 92 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:446` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      442  }
      443  
      444  # oracle_config_pfile_parse_db_name - Extract db_name from PFILE
      445  # Usage: db_name=$(oracle_config_pfile_parse_db_name "/tmp/init.ora")
>>>   446  oracle_config_pfile_parse_db_name() {
      447      local pfile="$1"
      448      oracle_config_pfile_parse_param "${pfile}" "db_name"
      449  }
      450  
```

**Decisão**: 

### 93 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:452` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      448      oracle_config_pfile_parse_param "${pfile}" "db_name"
      449  }
      450  
      451  # Aliases for backward compatibility
>>>   452  oracle_parse_param_from_pfile() { oracle_config_pfile_parse_param "$@"; }
      453  oracle_parse_db_name_from_pfile() { oracle_config_pfile_parse_db_name "$@"; }
      454  
      455  #===============================================================================
      456  # SECTION 6: PFILE Writing
```

**Decisão**: 

### 94 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:453` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      449  }
      450  
      451  # Aliases for backward compatibility
      452  oracle_parse_param_from_pfile() { oracle_config_pfile_parse_param "$@"; }
>>>   453  oracle_parse_db_name_from_pfile() { oracle_config_pfile_parse_db_name "$@"; }
      454  
      455  #===============================================================================
      456  # SECTION 6: PFILE Writing
      457  #===============================================================================
```

**Decisão**: 

### 95 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:465` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      461  # Options:
      462  #   --cluster-db TRUE|FALSE  - cluster_database setting (default: FALSE)
      463  #   --processes N            - processes setting (default: 1500)
      464  #   --local-listener STR     - local_listener setting (default: '')
>>>   465  oracle_config_pfile_write_bootstrap() {
      466      local outfile="$1" sga="$2" pga="$3"
      467      local db_unique_name="$4" dest_base="$5" admin_dir="$6" control_dir="$7"
      468      shift 7
      469      
```

**Decisão**: 

### 96 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_config.sh:473` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      469      
      470      # Parse options
      471      local cluster_db="FALSE" processes="1500" local_listener=""
      472      while [[ $# -gt 0 ]]; do
>>>   473          case "$1" in
      474              --cluster-db)     cluster_db="$2"; shift 2 ;;
      475              --processes)      processes="$2"; shift 2 ;;
      476              --local-listener) local_listener="$2"; shift 2 ;;
      477              *) warn "Unknown option: $1"; shift ;;
```

**Decisão**: 

### 97 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_config.sh:477` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      473          case "$1" in
      474              --cluster-db)     cluster_db="$2"; shift 2 ;;
      475              --processes)      processes="$2"; shift 2 ;;
      476              --local-listener) local_listener="$2"; shift 2 ;;
>>>   477              *) warn "Unknown option: $1"; shift ;;
      478          esac
      479      done
      480  
      481      rt_assert_nonempty "outfile" "${outfile}"
```

**Decisão**: 

### 98 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:517` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      513      log "[OK] Bootstrap PFILE created ($(wc -l < "${outfile}") lines)"
      514  }
      515  
      516  # Alias for backward compatibility
>>>   517  oracle_write_bootstrap_pfile() { oracle_config_pfile_write_bootstrap "$@"; }
      518  
      519  #===============================================================================
      520  # SECTION 7: PFILE Sanitization
      521  #===============================================================================
```

**Decisão**: 

### 99 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:549` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      545  #   --undo-tablespace TS  - undo_tablespace setting (default: UNDOTBS1)
      546  #   --processes N         - processes setting (default: 1500)
      547  #   --local-listener STR  - local_listener setting (default: '')
      548  #   --fra-size SIZE       - db_recovery_file_dest_size (default: 1500G)
>>>   549  oracle_config_pfile_sanitize() {
      550      local src="$1" dst="$2"
      551      local db="$3" unq="$4"
      552      local sga="$5" pga="$6"
      553      local dtype="$7" dbase="$8"
```

**Decisão**: 

### 100 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_config.sh:562` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      558      # Parse options
      559      local drop_hidden="0" cluster_db="FALSE" instance_num="1" thread="1"
      560      local undo_ts="UNDOTBS1" processes="1500" local_listener="" fra_size="1500G"
      561      while [[ $# -gt 0 ]]; do
>>>   562          case "$1" in
      563              --drop-hidden)      drop_hidden="1"; shift ;;
      564              --cluster-db)       cluster_db="$2"; shift 2 ;;
      565              --instance-number)  instance_num="$2"; shift 2 ;;
      566              --thread)           thread="$2"; shift 2 ;;
```

**Decisão**: 

### 101 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_config.sh:571` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      567              --undo-tablespace)  undo_ts="$2"; shift 2 ;;
      568              --processes)        processes="$2"; shift 2 ;;
      569              --local-listener)   local_listener="$2"; shift 2 ;;
      570              --fra-size)         fra_size="$2"; shift 2 ;;
>>>   571              *) warn "Unknown option: $1"; shift ;;
      572          esac
      573      done
      574  
      575      # Validate required parameters
```

**Decisão**: 

### 102 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:685` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      681      report_track_step_done 0 "PFILE sanitized: ${src_lines} -> ${dst_lines} lines"
      682  }
      683  
      684  # Alias for backward compatibility
>>>   685  oracle_sanitize_pfile() { oracle_config_pfile_sanitize "$@"; }
      686  
      687  #===============================================================================
      688  # SECTION 8: Configuration Utilities
      689  #===============================================================================
```

**Decisão**: 

### 103 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:693` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      689  #===============================================================================
      690  
      691  # oracle_config_print_paths - Print resolved paths
      692  # Usage: oracle_config_print_paths
>>>   693  oracle_config_print_paths() {
      694      echo
      695      echo "==================== Database Paths ===================="
      696      runtime_print_kv "ADMIN_DIR" "${ADMIN_DIR:-<not set>}"
      697      runtime_print_kv "DATA_DIR" "${DATA_DIR:-<not set>}"
```

**Decisão**: 

### 104 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_config.sh:705` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      701  }
      702  
      703  # oracle_config_host_report_callback - Callback for runtime_write_host_report
      704  # Usage: runtime_write_host_report "/tmp/host.txt" "oracle_config_host_report_callback"
>>>   705  oracle_config_host_report_callback() {
      706      echo "ORACLE_HOME=${ORACLE_HOME:-}"
      707      echo "ORACLE_SID=${ORACLE_SID:-}"
      708      echo "TARGET_SID=${TARGET_SID:-}"
      709      echo "ADMIN_DIR=${ADMIN_DIR:-}"
```

**Decisão**: 

### 105 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:109` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      105  
      106  # oracle_core_find_binary - Find Oracle binary in ORACLE_HOME or PATH
      107  # Usage: path=$(oracle_core_find_binary "sqlplus")
      108  # Returns: Full path to binary, or empty string if not found
>>>   109  oracle_core_find_binary() {
      110      local binary="$1"
      111      local path=""
      112      
      113      # First try ORACLE_HOME/bin
```

**Decisão**: 

### 106 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:128` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      124  
      125  # oracle_core_discover_binaries - Discover all Oracle binaries
      126  # Usage: oracle_core_discover_binaries
      127  # Sets global variables for binary paths
>>>   128  oracle_core_discover_binaries() {
      129      log_debug "Discovering Oracle binaries..."
      130      
      131      _ORACLE_SQLPLUS_PATH="$(oracle_core_find_binary "sqlplus")"
      132      _ORACLE_RMAN_PATH="$(oracle_core_find_binary "rman")"
```

**Decisão**: 

### 107 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:152` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      148  
      149  # oracle_core_require_binary - Ensure required binary is available
      150  # Usage: oracle_core_require_binary "sqlplus"
      151  # Dies if binary not found
>>>   152  oracle_core_require_binary() {
      153      local binary="$1"
      154      local path
      155      path="$(oracle_core_find_binary "${binary}")"
      156      
```

**Decisão**: 

### 108 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:163` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      159  }
      160  
      161  # oracle_core_require_binaries - Ensure multiple binaries are available
      162  # Usage: oracle_core_require_binaries sqlplus rman
>>>   163  oracle_core_require_binaries() {
      164      local binary
      165      for binary in "$@"; do
      166          oracle_core_require_binary "${binary}"
      167      done
```

**Decisão**: 

### 109 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:172` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      168  }
      169  
      170  # oracle_core_get_binary - Get cached binary path
      171  # Usage: SQLPLUS=$(oracle_core_get_binary "sqlplus")
>>>   172  oracle_core_get_binary() {
      173      local binary="$1"
      174      case "${binary}" in
      175          sqlplus) echo "${_ORACLE_SQLPLUS_PATH}" ;;
      176          rman)    echo "${_ORACLE_RMAN_PATH}" ;;
```

**Decisão**: 

### 110 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:188` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      184  }
      185  
      186  # oracle_core_has_binary - Check if binary is available (boolean)
      187  # Usage: if oracle_core_has_binary "srvctl"; then ...
>>>   188  oracle_core_has_binary() {
      189      local binary="$1"
      190      local path
      191      path="$(oracle_core_get_binary "${binary}")"
      192      [[ -n "${path}" ]] && [[ -x "${path}" ]]
```

**Decisão**: 

### 111 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:201` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      197  #===============================================================================
      198  
      199  # oracle_core_set_env - Set Oracle environment variables
      200  # Usage: oracle_core_set_env ORACLE_HOME="/u01/app/oracle" ORACLE_SID="ORCL"
>>>   201  oracle_core_set_env() {
      202      local kv key val
      203      for kv in "$@"; do
      204          key="${kv%%=*}"
      205          val="${kv#*=}"
```

**Decisão**: 

### 112 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:222` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      218  }
      219  
      220  # oracle_core_get_env - Get current Oracle environment as key=value pairs
      221  # Usage: oracle_core_get_env
>>>   222  oracle_core_get_env() {
      223      echo "ORACLE_HOME=${ORACLE_HOME:-}"
      224      echo "ORACLE_BASE=${ORACLE_BASE:-}"
      225      echo "ORACLE_SID=${ORACLE_SID:-}"
      226      echo "ORACLE_UNQNAME=${ORACLE_UNQNAME:-}"
```

**Decisão**: 

### 113 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:235` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      231  }
      232  
      233  # oracle_core_print_env - Print Oracle environment summary
      234  # Usage: oracle_core_print_env
>>>   235  oracle_core_print_env() {
      236      echo
      237      echo "==================== Oracle Environment ===================="
      238      runtime_print_kv "ORACLE_HOME" "${ORACLE_HOME:-<not set>}"
      239      runtime_print_kv "ORACLE_BASE" "${ORACLE_BASE:-<not set>}"
```

**Decisão**: 

### 114 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:249` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      245  }
      246  
      247  # oracle_core_validate_sid - Validate ORACLE_SID format
      248  # Usage: oracle_core_validate_sid "ORCL"
>>>   249  oracle_core_validate_sid() {
      250      local sid="${1:-${ORACLE_SID:-}}"
      251      rt_assert_nonempty "ORACLE_SID" "${sid}"
      252      rt_assert_sid_token "ORACLE_SID" "${sid}"
      253      log_debug "ORACLE_SID validated: ${sid}"
```

**Decisão**: 

### 115 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:258` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      254  }
      255  
      256  # oracle_core_set_sid - Set ORACLE_SID with validation
      257  # Usage: oracle_core_set_sid "ORCL"
>>>   258  oracle_core_set_sid() {
      259      local sid="$1"
      260      oracle_core_validate_sid "${sid}"
      261      export ORACLE_SID="${sid}"
      262      log_debug "ORACLE_SID set to: ${sid}"
```

**Decisão**: 

### 116 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:271` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      267  #===============================================================================
      268  
      269  # oracle_core_validate_env - Full environment validation
      270  # Usage: oracle_core_validate_env [--require-sid] [--require-sqlplus] [--require-rman]
>>>   271  oracle_core_validate_env() {
      272      local require_sid=0
      273      local require_sqlplus=0
      274      local require_rman=0
      275      local require_datapump=0
```

**Decisão**: 

### 117 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_core.sh:278` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      274      local require_rman=0
      275      local require_datapump=0
      276      
      277      while [[ $# -gt 0 ]]; do
>>>   278          case "$1" in
      279              --require-sid)      require_sid=1 ;;
      280              --require-sqlplus)  require_sqlplus=1 ;;
      281              --require-rman)     require_rman=1 ;;
      282              --require-datapump) require_datapump=1 ;;
```

**Decisão**: 

### 118 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_core.sh:283` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      279              --require-sid)      require_sid=1 ;;
      280              --require-sqlplus)  require_sqlplus=1 ;;
      281              --require-rman)     require_rman=1 ;;
      282              --require-datapump) require_datapump=1 ;;
>>>   283              *) warn "Unknown option: $1" ;;
      284          esac
      285          shift
      286      done
      287      
```

**Decisão**: 

### 119 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:321` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      317  }
      318  
      319  # oracle_core_is_validated - Check if environment has been validated
      320  # Usage: if oracle_core_is_validated; then ...
>>>   321  oracle_core_is_validated() {
      322      [[ ${_ORACLE_ENV_VALIDATED} -eq 1 ]]
      323  }
      324  
      325  #===============================================================================
```

**Decisão**: 

### 120 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:331` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      327  #===============================================================================
      328  
      329  # oracle_core_oratab_path - Get path to oratab file
      330  # Usage: ORATAB=$(oracle_core_oratab_path)
>>>   331  oracle_core_oratab_path() {
      332      local oratab=""
      333      
      334      if [[ -f "/etc/oratab" ]]; then
      335          oratab="/etc/oratab"
```

**Decisão**: 

### 121 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:401` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      397  SKIP_ORACLE_CMDS="${SKIP_ORACLE_CMDS:-0}"
      398  
      399  # oracle_core_skip_oracle_cmds - Check if Oracle commands should be skipped
      400  # Usage: if oracle_core_skip_oracle_cmds; then return 0; fi
>>>   401  oracle_core_skip_oracle_cmds() {
      402      [[ "${SKIP_ORACLE_CMDS:-0}" == "1" ]]
      403  }
      404  
      405  # oracle_core_set_test_mode - Enable/disable test mode
```

**Decisão**: 

### 122 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_core.sh:407` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      403  }
      404  
      405  # oracle_core_set_test_mode - Enable/disable test mode
      406  # Usage: oracle_core_set_test_mode 1
>>>   407  oracle_core_set_test_mode() {
      408      SKIP_ORACLE_CMDS="${1:-1}"
      409      export SKIP_ORACLE_CMDS
      410      log_debug "Test mode: SKIP_ORACLE_CMDS=${SKIP_ORACLE_CMDS}"
      411  }
```

**Decisão**: 

### 123 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:145` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      141  # dp_discover_commands - Find and validate Data Pump executables
      142  # Usage: dp_discover_commands
      143  # Sets: IMPDP_CMD, EXPDP_CMD
      144  # Uses: oracle_core_get_binary from oracle_core.sh
>>>   145  dp_discover_commands() {
      146      log_debug "Discovering Data Pump commands..."
      147  
      148      # Try oracle_core discovery first
      149      local impdp_path expdp_path
```

**Decisão**: 

### 124 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:266` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      262  #===============================================================================
      263  
      264  # dp_list_parfiles - List all parfiles in directory, sorted
      265  # Usage: mapfile -t parfiles < <(dp_list_parfiles "/path/to/parfiles")
>>>   266  dp_list_parfiles() {
      267      local parfiles_dir="$1"
      268  
      269      rt_assert_dir_exists "parfiles_dir" "${parfiles_dir}"
      270  
```

**Decisão**: 

### 125 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:276` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      272  }
      273  
      274  # dp_parfile_has_content - Check if parfile has CONTENT parameter
      275  # Usage: if dp_parfile_has_content "/path/to/file.par"; then ...
>>>   276  dp_parfile_has_content() {
      277      local parfile="$1"
      278      grep -q "^CONTENT=" "${parfile}" 2>/dev/null
      279  }
      280  
```

**Decisão**: 

### 126 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:283` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      279  }
      280  
      281  # dp_parfile_has_query - Check if parfile has QUERY parameter
      282  # Usage: if dp_parfile_has_query "/path/to/file.par"; then ...
>>>   283  dp_parfile_has_query() {
      284      local parfile="$1"
      285      grep -q "^QUERY=" "${parfile}" 2>/dev/null
      286  }
      287  
```

**Decisão**: 

### 127 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:318` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      314  }
      315  
      316  # dp_cleanup_temp_parfiles - Remove temporary parfiles
      317  # Usage: dp_cleanup_temp_parfiles "/path/to/parfiles"
>>>   318  dp_cleanup_temp_parfiles() {
      319      local parfiles_dir="$1"
      320      find "${parfiles_dir}" -name "*.par.tmp" -type f -delete 2>/dev/null || true
      321  }
      322  
```

**Decisão**: 

### 128 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:327` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      323  # dp_prepare_parfile - Prepare parfile for operation (handles METADATA_ONLY, mode)
      324  # Usage: result=$(dp_prepare_parfile "/path/to/file.par" "import" 1)
      325  # Args: parfile, mode (export|import|import-dumpfile|import-networklink), metadata_only
      326  # Returns: "effective_parfile:is_temp" (e.g., "/tmp/file.par.tmp:1")
>>>   327  dp_prepare_parfile() {
      328      local parfile="$1"
      329      local mode="$2"
      330      local metadata_only="${3:-0}"
      331  
```

**Decisão**: 

### 129 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:369` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      365  #===============================================================================
      366  
      367  # dp_build_common_args - Build common Data Pump arguments
      368  # Usage: args=$(dp_build_common_args "parfile" "parallel" "metadata_only")
>>>   369  dp_build_common_args() {
      370      local parfile="$1"
      371      local parallel="${2:-${DP_PARALLEL_DEGREE}}"
      372      local metadata_only="${3:-0}"
      373  
```

**Decisão**: 

### 130 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_datapump.sh:382` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      378      args+="metrics=${DP_METRICS} "
      379  
      380      # Add CONTENT=METADATA_ONLY if needed and not in parfile
      381      if [[ "${metadata_only}" -eq 1 ]]; then
>>>   382          if ! dp_parfile_has_content "${parfile}"; then
      383              args+="content=METADATA_ONLY "
      384          fi
      385      fi
      386  
```

**Decisão**: 

### 131 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_datapump.sh:820` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      816      local parfiles=()
      817      local log_dir=""
      818  
      819      while [[ $# -gt 0 ]]; do
>>>   820          case "$1" in
      821              --network-link)   network_link="$2"; shift 2 ;;
      822              --scn)            scn="$2"; shift 2 ;;
      823              --directory)      directory="$2"; shift 2 ;;
      824              --max-concurrent) max_concurrent="$2"; shift 2 ;;
```

**Decisão**: 

### 132 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_datapump.sh:829` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      825              --metadata-only)  metadata_only=1; shift ;;
      826              --log-dir)        log_dir="$2"; shift 2 ;;
      827              *)
      828                  # Assume it's a parfile
>>>   829                  parfiles+=("$1")
      830                  shift
      831                  ;;
      832          esac
      833      done
```

**Decisão**: 

### 133 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:857` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      853  
      854      log_info "Starting parallel import of ${total} parfiles (max concurrent: ${max_concurrent})"
      855  
      856      # Define callback for queue_run_parallel
>>>   857      _dp_import_callback() {
      858          local _idx="$1"  # Index unused but required by callback signature
      859          local parfile="$2"
      860          local parfile_name
      861          parfile_name="$(basename "${parfile}" .par)"
```

**Decisão**: 

### 134 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:875` · **Effort**: 5min

> Environment variable 'network_link' should use ALL_CAPS naming convention.

```bash
      871              "${metadata_only}"
      872      }
      873  
      874      # Export necessary variables for the callback
>>>   875      export connection network_link scn directory log_dir metadata_only
      876  
      877      # Use queue_run_parallel
      878      local result
      879      result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 135 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:875` · **Effort**: 5min

> Environment variable 'connection' should use ALL_CAPS naming convention.

```bash
      871              "${metadata_only}"
      872      }
      873  
      874      # Export necessary variables for the callback
>>>   875      export connection network_link scn directory log_dir metadata_only
      876  
      877      # Use queue_run_parallel
      878      local result
      879      result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 136 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:875` · **Effort**: 5min

> Environment variable 'scn' should use ALL_CAPS naming convention.

```bash
      871              "${metadata_only}"
      872      }
      873  
      874      # Export necessary variables for the callback
>>>   875      export connection network_link scn directory log_dir metadata_only
      876  
      877      # Use queue_run_parallel
      878      local result
      879      result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 137 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:875` · **Effort**: 5min

> Environment variable 'directory' should use ALL_CAPS naming convention.

```bash
      871              "${metadata_only}"
      872      }
      873  
      874      # Export necessary variables for the callback
>>>   875      export connection network_link scn directory log_dir metadata_only
      876  
      877      # Use queue_run_parallel
      878      local result
      879      result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 138 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:875` · **Effort**: 5min

> Environment variable 'log_dir' should use ALL_CAPS naming convention.

```bash
      871              "${metadata_only}"
      872      }
      873  
      874      # Export necessary variables for the callback
>>>   875      export connection network_link scn directory log_dir metadata_only
      876  
      877      # Use queue_run_parallel
      878      local result
      879      result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 139 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7684`
**Local**: `lib/oracle_datapump.sh:875` · **Effort**: 5min

> Environment variable 'metadata_only' should use ALL_CAPS naming convention.

```bash
      871              "${metadata_only}"
      872      }
      873  
      874      # Export necessary variables for the callback
>>>   875      export connection network_link scn directory log_dir metadata_only
      876  
      877      # Use queue_run_parallel
      878      local result
      879      result=$(queue_run_parallel "${max_concurrent}" _dp_import_callback "${parfiles[@]}")
```

**Decisão**: 

### 140 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:904` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      900  
      901  # dp_analyze_batch_results - Analyze batch import results using report.sh
      902  # Usage: dp_analyze_batch_results "log_dir" "${parfiles[@]}"
      903  # Prints summary and returns total rows imported
>>>   904  dp_analyze_batch_results() {
      905      local log_dir="$1"
      906      shift
      907      local parfiles=("$@")
      908      
```

**Decisão**: 

### 141 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_datapump.sh:949` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      945  #===============================================================================
      946  
      947  # dp_print_config - Print Data Pump configuration
      948  # Usage: dp_print_config
>>>   949  dp_print_config() {
      950      echo
      951      echo "==================== Data Pump Configuration ===================="
      952      runtime_print_kv "IMPDP_CMD" "${IMPDP_CMD}"
      953      runtime_print_kv "EXPDP_CMD" "${EXPDP_CMD}"
```

**Decisão**: 

### 142 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:79` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       75  # Config file format:
       76  #   ORACLE_HOME=/u01/app/oracle/product/19c/dbhome_1
       77  #   ORACLE_SID=ORCL
       78  #   ORACLE_BASE=/u01/app/oracle
>>>    79  oracle_env_load_config() {
       80      local config_file="${1:-}"
       81      
       82      # Set defaults first
       83      oracle_env_set_defaults
```

**Decisão**: 

### 143 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:103` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       99  }
      100  
      101  # oracle_env_load_config_with_defaults - Load config with explicit defaults
      102  # Usage: oracle_env_load_config_with_defaults "/path/to/config" "ORACLE_SID=ORCL"
>>>   103  oracle_env_load_config_with_defaults() {
      104      local config_file="$1"
      105      shift
      106      
      107      # Set standard defaults
```

**Decisão**: 

### 144 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:121` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      117  }
      118  
      119  # oracle_env_set_defaults - Set default Oracle environment values
      120  # Usage: oracle_env_set_defaults
>>>   121  oracle_env_set_defaults() {
      122      local default
      123      for default in "${_ORACLE_ENV_DEFAULTS[@]}"; do
      124          local key="${default%%=*}"
      125          local val="${default#*=}"
```

**Decisão**: 

### 145 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:148` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      144  #===============================================================================
      145  
      146  # oracle_env_validate - Validate Oracle environment is properly configured
      147  # Usage: oracle_env_validate [--require-sid] [--require-sqlplus]
>>>   148  oracle_env_validate() {
      149      log_debug "Validating Oracle environment..."
      150      
      151      # Delegate to oracle_core
      152      oracle_core_validate_env "$@"
```

**Decisão**: 

### 146 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:164` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      160  }
      161  
      162  # oracle_env_require_vars - Require specific Oracle variables
      163  # Usage: oracle_env_require_vars "ORACLE_HOME" "ORACLE_SID"
>>>   164  oracle_env_require_vars() {
      165      runtime_require_vars "$@"
      166  }
      167  
      168  #===============================================================================
```

**Decisão**: 

### 147 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:174` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      170  #===============================================================================
      171  
      172  # oracle_env_init_session - Initialize Oracle session with logging
      173  # Usage: oracle_env_init_session "/var/log/oracle" "restore"
>>>   174  oracle_env_init_session() {
      175      local logs_base="$1"
      176      local prefix="${2:-oracle}"
      177  
      178      # Use session.sh session management
```

**Decisão**: 

### 148 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:188` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      184  }
      185  
      186  # oracle_env_get_session_dir - Get current session directory
      187  # Usage: DIR=$(oracle_env_get_session_dir)
>>>   188  oracle_env_get_session_dir() {
      189      echo "${SESSION_DIR:-}"
      190  }
      191  
      192  # oracle_env_get_session_id - Get current session ID
```

**Decisão**: 

### 149 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:194` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      190  }
      191  
      192  # oracle_env_get_session_id - Get current session ID
      193  # Usage: ID=$(oracle_env_get_session_id)
>>>   194  oracle_env_get_session_id() {
      195      echo "${SESSION_ID:-}"
      196  }
      197  
      198  #===============================================================================
```

**Decisão**: 

### 150 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:212` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      208  #   --require-sid       Require ORACLE_SID to be set
      209  #   --require-sqlplus   Require sqlplus binary
      210  #   --require-rman      Require rman binary
      211  #   --require-datapump  Require impdp/expdp binaries
>>>   212  oracle_env_init() {
      213      local config_file=""
      214      local logs_dir=""
      215      local logs_prefix="oracle"
      216      local require_args=()
```

**Decisão**: 

### 151 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:219` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      215      local logs_prefix="oracle"
      216      local require_args=()
      217      
      218      while [[ $# -gt 0 ]]; do
>>>   219          case "$1" in
      220              --config)
      221                  config_file="$2"
      222                  shift 2
      223                  ;;
```

**Decisão**: 

### 152 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:233` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      229                  logs_prefix="$2"
      230                  shift 2
      231                  ;;
      232              --require-sid|--require-sqlplus|--require-rman|--require-datapump)
>>>   233                  require_args+=("$1")
      234                  shift
      235                  ;;
      236              *)
      237                  warn "Unknown option: $1"
```

**Decisão**: 

### 153 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:237` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      233                  require_args+=("$1")
      234                  shift
      235                  ;;
      236              *)
>>>   237                  warn "Unknown option: $1"
      238                  shift
      239                  ;;
      240          esac
      241      done
```

**Decisão**: 

### 154 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:294` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      290  #   --oracle-config FILE  Load Oracle configuration
      291  #   --oracle-require-sid  Require ORACLE_SID
      292  #   --oracle-require-sql  Require sqlplus
      293  #   --oracle-require-rman Require rman
>>>   294  oracle_env_setup() {
      295      local core_args=()
      296      local oracle_config=""
      297      local oracle_require_args=()
      298      
```

**Decisão**: 

### 155 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:300` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      296      local oracle_config=""
      297      local oracle_require_args=()
      298      
      299      while [[ $# -gt 0 ]]; do
>>>   300          case "$1" in
      301              # Core options
      302              --logdir|--logbase|--session-dir|--session-prefix|--queue-max)
      303                  core_args+=("$1" "$2")
      304                  shift 2
```

**Decisão**: 

### 156 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:303` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      299      while [[ $# -gt 0 ]]; do
      300          case "$1" in
      301              # Core options
      302              --logdir|--logbase|--session-dir|--session-prefix|--queue-max)
>>>   303                  core_args+=("$1" "$2")
      304                  shift 2
      305                  ;;
      306              --enable-err-trap|--no-queue-init|--no-session-init|--no-log-init)
      307                  core_args+=("$1")
```

**Decisão**: 

### 157 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:303` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      299      while [[ $# -gt 0 ]]; do
      300          case "$1" in
      301              # Core options
      302              --logdir|--logbase|--session-dir|--session-prefix|--queue-max)
>>>   303                  core_args+=("$1" "$2")
      304                  shift 2
      305                  ;;
      306              --enable-err-trap|--no-queue-init|--no-session-init|--no-log-init)
      307                  core_args+=("$1")
```

**Decisão**: 

### 158 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:307` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      303                  core_args+=("$1" "$2")
      304                  shift 2
      305                  ;;
      306              --enable-err-trap|--no-queue-init|--no-session-init|--no-log-init)
>>>   307                  core_args+=("$1")
      308                  shift
      309                  ;;
      310              # Oracle options
      311              --oracle-config)
```

**Decisão**: 

### 159 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_env.sh:332` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      328                  oracle_require_args+=("--require-datapump")
      329                  shift
      330                  ;;
      331              *)
>>>   332                  warn "Unknown option: $1"
      333                  shift
      334                  ;;
      335          esac
      336      done
```

**Decisão**: 

### 160 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:369` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      365  
      366  # oracle_env_get_info - Get Oracle environment information as associative array
      367  # Usage: eval "$(oracle_env_get_info)"
      368  #        echo "${ORACLE_ENV_INFO[ORACLE_HOME]}"
>>>   369  oracle_env_get_info() {
      370      echo "declare -A ORACLE_ENV_INFO"
      371      echo "ORACLE_ENV_INFO[ORACLE_HOME]=\"${ORACLE_HOME:-}\""
      372      echo "ORACLE_ENV_INFO[ORACLE_BASE]=\"${ORACLE_BASE:-}\""
      373      echo "ORACLE_ENV_INFO[ORACLE_SID]=\"${ORACLE_SID:-}\""
```

**Decisão**: 

### 161 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:383` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      379  }
      380  
      381  # oracle_env_print_info - Print Oracle environment information
      382  # Usage: oracle_env_print_info
>>>   383  oracle_env_print_info() {
      384      oracle_core_print_env
      385      
      386      if [[ -n "${SESSION_ID:-}" ]]; then
      387          echo
```

**Decisão**: 

### 162 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:406` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      402  }
      403  
      404  # oracle_env_print_config_vars - Print Oracle configuration variables
      405  # Usage: oracle_env_print_config_vars
>>>   406  oracle_env_print_config_vars() {
      407      config_print \
      408          "ORACLE_HOME" \
      409          "ORACLE_BASE" \
      410          "ORACLE_SID" \
```

**Decisão**: 

### 163 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:423` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      419  #===============================================================================
      420  
      421  # oracle_env_switch_sid - Switch to a different SID
      422  # Usage: oracle_env_switch_sid "NEWORCL"
>>>   423  oracle_env_switch_sid() {
      424      local new_sid="$1"
      425      local old_sid="${ORACLE_SID:-}"
      426      
      427      # Validate new SID
```

**Decisão**: 

### 164 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_env.sh:450` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      446  }
      447  
      448  # oracle_env_use_home - Set ORACLE_HOME and update PATH
      449  # Usage: oracle_env_use_home "/u01/app/oracle/product/19c/dbhome_1"
>>>   450  oracle_env_use_home() {
      451      local new_home="$1"
      452      
      453      rt_assert_nonempty "ORACLE_HOME" "${new_home}"
      454      rt_assert_abs_path "ORACLE_HOME" "${new_home}"
```

**Decisão**: 

### 165 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:83` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       79  
       80  # oracle_instance_list_sids - List all running Oracle instances (from PMON)
       81  # Usage: oracle_instance_list_sids | while read sid; do ...; done
       82  # Note: Uses ps -eo args= to get full process name with correct case
>>>    83  oracle_instance_list_sids() {
       84      log_debug "[CHECK] Listing active PMON processes" >&2
       85      ps -eo args= | awk '/^ora_pmon_[A-Za-z0-9_]+$/ {sub(/^ora_pmon_/,""); print}' | sort -u
       86  }
       87  
```

**Decisão**: 

### 166 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:105` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      101  }
      102  
      103  # oracle_instance_is_pmon_running - Check if PMON is running for SID
      104  # Usage: oracle_instance_is_pmon_running [sid] && echo "Running"
>>>   105  oracle_instance_is_pmon_running() {
      106      local sid="${1:-${ORACLE_SID:-}}"
      107      [[ -n "$(oracle_instance_get_pmon "${sid}")" ]]
      108  }
      109  
```

**Decisão**: 

### 167 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:119` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      115  # Usage: oracle_instance_ping [sid]
      116  # Returns: 0=UP, 10=NOT_STARTED, 11=OTHER_ERROR
      117  # Note: All log output goes to stderr
      118  # Uses: oracle_sql_sysdba_ping_sid from oracle_sql.sh
>>>   119  oracle_instance_ping() {
      120      local sid="${1:-${ORACLE_SID:-}}"
      121  
      122      rt_assert_nonempty "sid" "${sid}"
      123  
```

**Decisão**: 

### 168 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:178` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      174      local db_name="${ORACLE_UNQNAME:-}" use_srvctl=0
      175      local retry=1 retry_delay=5
      176      
      177      while [[ $# -gt 0 ]]; do
>>>   178          case "$1" in
      179              --mode)       mode="$2"; shift 2 ;;
      180              --pfile)      pfile="$2"; shift 2 ;;
      181              --sid)        sid="$2"; shift 2 ;;
      182              --db-name)    db_name="$2"; shift 2 ;;
```

**Decisão**: 

### 169 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:186` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      182              --db-name)    db_name="$2"; shift 2 ;;
      183              --use-srvctl) use_srvctl=1; shift ;;
      184              --retry)      retry="$2"; shift 2 ;;
      185              --retry-delay) retry_delay="$2"; shift 2 ;;
>>>   186              *) warn "Unknown option: $1"; shift ;;
      187          esac
      188      done
      189  
      190      rt_assert_nonempty "sid" "${sid}"
```

**Decisão**: 

### 170 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:227` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      223  
      224      local out rc start duration
      225      start=$(date +%s)
      226  
>>>   227      _oracle_instance_startup_exec() {
      228          local _sid="$1" _sql_cmd="$2"
      229          oracle_sql_sysdba_exec_sid_capture out "${_sid}" "whenever sqlerror exit 1
      230  ${_sql_cmd}"
      231      }
```

**Decisão**: 

### 171 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:255` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      251  }
      252  
      253  # oracle_instance_startup_nomount - Start instance in NOMOUNT mode with PFILE
      254  # Usage: oracle_instance_startup_nomount <pfile> [sid]
>>>   255  oracle_instance_startup_nomount() {
      256      local pfile="$1"
      257      local sid="${2:-${ORACLE_SID:-}}"
      258      
      259      oracle_instance_startup --mode nomount --pfile "${pfile}" --sid "${sid}"
```

**Decisão**: 

### 172 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:280` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      276      local db_name="${ORACLE_UNQNAME:-}" use_srvctl=0
      277      local timeout=300
      278      
      279      while [[ $# -gt 0 ]]; do
>>>   280          case "$1" in
      281              --mode)       mode="$2"; shift 2 ;;
      282              --sid)        sid="$2"; shift 2 ;;
      283              --db-name)    db_name="$2"; shift 2 ;;
      284              --use-srvctl) use_srvctl=1; shift ;;
```

**Decisão**: 

### 173 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:286` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      282              --sid)        sid="$2"; shift 2 ;;
      283              --db-name)    db_name="$2"; shift 2 ;;
      284              --use-srvctl) use_srvctl=1; shift ;;
      285              --timeout)    timeout="$2"; shift 2 ;;
>>>   286              *) warn "Unknown option: $1"; shift ;;
      287          esac
      288      done
      289  
      290      rt_assert_nonempty "sid" "${sid}"
```

**Decisão**: 

### 174 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:338` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      334  }
      335  
      336  # oracle_instance_shutdown_abort - Shutdown instance with ABORT
      337  # Usage: oracle_instance_shutdown_abort [sid]
>>>   338  oracle_instance_shutdown_abort() {
      339      local sid="${1:-${ORACLE_SID:-}}"
      340      oracle_instance_shutdown --mode abort --sid "${sid}"
      341  }
      342  
```

**Decisão**: 

### 175 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:360` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      356      local allow_cleanup=0 auto_yes=0
      357      local shutdown_mode="abort"
      358      
      359      while [[ $# -gt 0 ]]; do
>>>   360          case "$1" in
      361              --sid)            sid="$2"; shift 2 ;;
      362              --allow-cleanup)  allow_cleanup=1; shift ;;
      363              --auto-yes)       auto_yes=1; shift ;;
      364              --shutdown-mode)  shutdown_mode="$2"; shift 2 ;;
```

**Decisão**: 

### 176 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:365` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      361              --sid)            sid="$2"; shift 2 ;;
      362              --allow-cleanup)  allow_cleanup=1; shift ;;
      363              --auto-yes)       auto_yes=1; shift ;;
      364              --shutdown-mode)  shutdown_mode="$2"; shift 2 ;;
>>>   365              *) warn "Unknown option: $1"; shift ;;
      366          esac
      367      done
      368  
      369      rt_assert_nonempty "sid" "${sid}"
```

**Decisão**: 

### 177 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:432` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      428      local sid="${ORACLE_SID:-}"
      429      local mode="open" pfile=""
      430      
      431      while [[ $# -gt 0 ]]; do
>>>   432          case "$1" in
      433              --sid)   sid="$2"; shift 2 ;;
      434              --mode)  mode="$2"; shift 2 ;;
      435              --pfile) pfile="$2"; shift 2 ;;
      436              *) warn "Unknown option: $1"; shift ;;
```

**Decisão**: 

### 178 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_instance.sh:436` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      432          case "$1" in
      433              --sid)   sid="$2"; shift 2 ;;
      434              --mode)  mode="$2"; shift 2 ;;
      435              --pfile) pfile="$2"; shift 2 ;;
>>>   436              *) warn "Unknown option: $1"; shift ;;
      437          esac
      438      done
      439  
      440      rt_assert_nonempty "sid" "${sid}"
```

**Decisão**: 

### 179 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_instance.sh:517` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
      513      
      514      # Check if RAC
      515      if oracle_cluster_is_rac; then
      516          # Query from database
>>>   517          if ! oracle_core_skip_oracle_cmds && declare -f oracle_sql_sysdba_query >/dev/null 2>&1; then
      518              local thread
      519              thread="$(oracle_sql_sysdba_query "SELECT thread# FROM v\$instance;" 2>/dev/null | tr -d '[:space:]' || echo "")"
      520              if [[ -n "${thread}" ]]; then
      521                  echo "${thread}"
```

**Decisão**: 

### 180 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_instance.sh:554` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      550  #===============================================================================
      551  
      552  # oracle_instance_print_info - Print instance information
      553  # Usage: oracle_instance_print_info [sid]
>>>   554  oracle_instance_print_info() {
      555      local sid="${1:-${ORACLE_SID:-}}"
      556      
      557      echo
      558      echo "==================== Instance Information ===================="
```

**Decisão**: 

### 181 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:89` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       85  #===============================================================================
       86  
       87  # oracle_oci_validate_config - Validate required OCI configuration
       88  # Usage: oracle_oci_validate_config
>>>    89  oracle_oci_validate_config() {
       90      rt_assert_nonempty "OCI_NAMESPACE" "${OCI_NAMESPACE}"
       91      rt_assert_nonempty "OCI_BUCKET_NAME" "${OCI_BUCKET_NAME}"
       92      rt_assert_nonempty "OCI_EXPORT_CREDENTIAL" "${OCI_EXPORT_CREDENTIAL}"
       93      rt_assert_nonempty "OCI_IMPORT_CREDENTIAL" "${OCI_IMPORT_CREDENTIAL}"
```

**Decisão**: 

### 182 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:105` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      101  
      102  # oracle_oci_generate_path - Generate unique migration path with timestamp
      103  # Usage: path=$(oracle_oci_generate_path)
      104  # Returns: Path like "migrate_20260113_143052" or "base/migrate_20260113_143052"
>>>   105  oracle_oci_generate_path() {
      106      local timestamp
      107      timestamp=$(date +%Y%m%d_%H%M%S)
      108  
      109      if [[ -n "${OCI_BASE_PATH}" ]]; then
```

**Decisão**: 

### 183 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:119` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      115  
      116  # oracle_oci_build_url - Build full OCI dumpfile URL
      117  # Usage: url=$(oracle_oci_build_url "migrate_20260113" "parfile_name")
      118  # Returns: Full URL with %L placeholder for Data Pump parallel files
>>>   119  oracle_oci_build_url() {
      120      local oci_path="$1"
      121      local parfile_name="$2"
      122  
      123      rt_assert_nonempty "oci_path" "${oci_path}"
```

**Decisão**: 

### 184 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:132` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      128  }
      129  
      130  # oracle_oci_build_object_path - Build object path (without URL prefix)
      131  # Usage: path=$(oracle_oci_build_object_path "migrate_20260113" "file.dmp")
>>>   132  oracle_oci_build_object_path() {
      133      local oci_path="$1"
      134      local filename="$2"
      135      echo "${oci_path}/${filename}"
      136  }
```

**Decisão**: 

### 185 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:144` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      140  #===============================================================================
      141  
      142  # oracle_oci_mark_ready - Mark export as complete (for import coordination)
      143  # Usage: oracle_oci_mark_ready "log_dir" "parfile_name" "exit_code"
>>>   144  oracle_oci_mark_ready() {
      145      local log_dir="$1"
      146      local parfile_name="$2"
      147      local exit_code="${3:-0}"
      148      
```

**Decisão**: 

### 186 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:173` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      169  }
      170  
      171  # oracle_oci_get_status - Get export status from ready file
      172  # Usage: status=$(oracle_oci_get_status "log_dir" "parfile_name")
>>>   173  oracle_oci_get_status() {
      174      local log_dir="$1"
      175      local parfile_name="$2"
      176      
      177      if queue_is_ready "${log_dir}/exports" "${parfile_name}"; then
```

**Decisão**: 

### 187 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:190` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      186  #===============================================================================
      187  
      188  # oracle_oci_cli_available - Check if OCI CLI is available
      189  # Usage: if oracle_oci_cli_available; then ...
>>>   190  oracle_oci_cli_available() {
      191      has_cmd oci
      192  }
      193  
      194  # oracle_oci_list_objects - List objects in bucket path (requires OCI CLI)
```

**Decisão**: 

### 188 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_oci.sh:245` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      241  #===============================================================================
      242  
      243  # oracle_oci_print_config - Print OCI configuration summary
      244  # Usage: oracle_oci_print_config
>>>   245  oracle_oci_print_config() {
      246      echo
      247      echo "==================== OCI Configuration ===================="
      248      runtime_print_kv "OCI_BASE_URL" "${OCI_BASE_URL}"
      249      runtime_print_kv "OCI_NAMESPACE" "${OCI_NAMESPACE}"
```

**Decisão**: 

### 189 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:48` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       44  #===============================================================================
       45  # SECTION 1: Internal Helpers & Fail Early
       46  #===============================================================================
       47  
>>>    48  _rman_ensure_mounted() {
       49      # Query actual database state from v$instance.status (STARTED/MOUNTED/OPEN)
       50      local state
       51      state=$(oracle_sql_sysdba_query "select status from v\$instance;" 2>/dev/null | tr -d '[:space:]')
       52      [[ "${state}" == "MOUNTED" || "${state}" == "OPEN" ]] || \
```

**Decisão**: 

### 190 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:56` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       52      [[ "${state}" == "MOUNTED" || "${state}" == "OPEN" ]] || \
       53          die "Banco de dados precisa estar em MOUNT ou OPEN para esta operacao (Atual: ${state})"
       54  }
       55  
>>>    56  _rman_validate_discovery() {
       57      local disc="${1:-${DISC:-}}"
       58      [[ -n "${disc}" ]] || die "Variavel DISC nao definida"
       59      [[ -f "${disc}" ]] || die "Arquivo de descoberta nao encontrado: ${disc}"
       60  }
```

**Decisão**: 

### 191 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:62` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       58      [[ -n "${disc}" ]] || die "Variavel DISC nao definida"
       59      [[ -f "${disc}" ]] || die "Arquivo de descoberta nao encontrado: ${disc}"
       60  }
       61  
>>>    62  _rman_clean_name() {
       63      local path="${1?ERROR: Missing required parameter: path}"
       64      local ftype="${2:-dbf}"
       65      local fname="${path##*/}"
       66  
```

**Decisão**: 

### 192 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:80` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       76  #===============================================================================
       77  # SECTION 2: Channel Management
       78  #===============================================================================
       79  
>>>    80  oracle_rman_auto_channels() {
       81      local n; n="$(nproc 2>/dev/null || echo 4)"
       82      if [[ -z "${RMAN_CHANNELS_OVERRIDE:-}" ]]; then
       83          RMAN_CHANNELS=$(( n >= 8 ? 8 : (n >= 4 ? 4 : n) ))
       84          log "[AUTO] RMAN_CHANNELS=${RMAN_CHANNELS} (CPUs: ${n})"
```

**Decisão**: 

### 193 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:91` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       87          log "[CONFIG] RMAN_CHANNELS=${RMAN_CHANNELS} (Manual)"
       88      fi
       89  }
       90  
>>>    91  oracle_rman_channels_alloc() {
       92      local i; for i in $(seq 1 "${RMAN_CHANNELS:-4}"); do
       93          echo "  allocate channel c${i} device type disk;"
       94      done
       95  }
```

**Decisão**: 

### 194 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:97` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       93          echo "  allocate channel c${i} device type disk;"
       94      done
       95  }
       96  
>>>    97  oracle_rman_channels_release() {
       98      local i; for i in $(seq 1 "${RMAN_CHANNELS:-4}"); do
       99          echo "  release channel c${i};"
      100      done
      101  }
```

**Decisão**: 

### 195 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:131` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      127      fi
      128      return 1
      129  }
      130  
>>>   131  oracle_rman_backup_discover() {
      132      local root="${1?ERROR: Missing required parameter: root}"
      133      local max_depth="${2:-10}"
      134  
      135      # Track operation
```

**Decisão**: 

### 196 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:182` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      178  # Detect what's in the RMAN catalog after cataloging
      179  # Must be called AFTER catalog phase when database is MOUNTED
      180  # Sets BACKUP_TYPE based on actual catalog contents
      181  #-------------------------------------------------------------------------------
>>>   182  oracle_rman_detect_catalog_contents() {
      183      _rman_ensure_mounted
      184  
      185      log "[CATALOG-DETECT] Querying catalog for available backup types..."
      186  
```

**Decisão**: 

### 197 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:249` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      245  #===============================================================================
      246  # SECTION 4: Unified Transformation Engine
      247  #===============================================================================
      248  
>>>   249  oracle_rman_init_transformation() {
      250      local disc="${1:-${DISC:-}}"
      251      _rman_validate_discovery "${disc}"
      252  
      253      # Track operation
```

**Decisão**: 

### 198 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:338` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      334  
      335      report_track_step_done 0 "Built ${total_trans} transformations (${df_count} DF, ${tf_count} TF, ${rl_count} RL)"
      336  }
      337  
>>>   338  oracle_rman_build_newname_lines() {
      339      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      340      for key in "${_RMAN_TRANS_KEYS[@]}"; do
      341          local id="${key%|*}" type="${_RMAN_TRANS_TYPE[$key]}"
      342          [[ "${type}" == "RL" ]] && continue || true
```

**Decisão**: 

### 199 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:349` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      345          printf "  set newname for %s %s to '%s';\n" "${cmd}" "${id}" "${_RMAN_TRANS_DST[$key]}"
      346      done
      347  }
      348  
>>>   349  oracle_rman_build_redo_rename() {
      350      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      351      for key in "${_RMAN_TRANS_KEYS[@]}"; do
      352          [[ "${_RMAN_TRANS_TYPE[$key]}" == "RL" ]] || continue
      353          printf "alter database rename file '%s' to '%s';\n" "${_RMAN_TRANS_SRC[$key]}" "${_RMAN_TRANS_DST[$key]}"
```

**Decisão**: 

### 200 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:357` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      353          printf "alter database rename file '%s' to '%s';\n" "${_RMAN_TRANS_SRC[$key]}" "${_RMAN_TRANS_DST[$key]}"
      354      done
      355  }
      356  
>>>   357  oracle_rman_build_tempfile_rename() {
      358      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      359      for key in "${_RMAN_TRANS_KEYS[@]}"; do
      360          [[ "${_RMAN_TRANS_TYPE[$key]}" == "TF" ]] || continue
      361          # Rename tempfile path in controlfile (same as redo logs)
```

**Decisão**: 

### 201 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:370` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      366  #===============================================================================
      367  # SECTION 5: RMAN Operations
      368  #===============================================================================
      369  
>>>   370  oracle_rman_generate_discovery_map() {
      371      local output="${1:-${DISC:-/tmp/discovery_map.txt}}"
      372  
      373      # Track operation
      374      report_track_step "Generate RMAN discovery map"
```

**Decisão**: 

### 202 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:510` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      506  
      507      return "${rc}"
      508  }
      509  
>>>   510  oracle_rman_write_cmdfile_run() {
      511      local file="$1"
      512      local dbid="${2:-}"
      513      local post="${3:-}"
      514      local body; body="$(cat)"
```

**Decisão**: 

### 203 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:531` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      527  #===============================================================================
      528  # SECTION 6: Summary & Previews
      529  #===============================================================================
      530  
>>>   531  oracle_rman_print_discovery_summary() {
      532      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      533      
      534      local df=0 tf=0 rl=0
      535      for key in "${_RMAN_TRANS_KEYS[@]}"; do
```

**Decisão**: 

### 204 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:559` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      555  _RMAN_PITR_MAX=""
      556  _RMAN_PITR_MIN_SCN=""
      557  _RMAN_PITR_MAX_SCN=""
      558  
>>>   559  oracle_rman_print_restore_options() {
      560      echo
      561      echo "================================================================"
      562      echo "  RESTORE OPTIONS"
      563      echo "================================================================"
```

**Decisão**: 

### 205 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:718` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      714      sed -n "1,${max_lines}p" "${cmdfile}" | cat -n
      715      echo "─────────────────────────────────────────────────────────────"
      716  }
      717  
>>>   718  oracle_rman_generate_post_restore_sql() {
      719      local file="$1"
      720      {
      721          echo "-- Post-Restore SQL (Auto-generated)"
      722          echo "-- Order: Rename files (MOUNT) -> OPEN RESETLOGS"
```

**Decisão**: 

### 206 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:774` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      770  #===============================================================================
      771  # SECTION 7: Reports & Window
      772  #===============================================================================
      773  
>>>   774  oracle_rman_get_restore_window() {
      775      _rman_ensure_mounted
      776      # Query restore window from multiple sources to handle both:
      777      # 1. RMAN backup sets (V$BACKUP_SET, V$BACKUP_REDOLOG)
      778      # 2. Image copies / cataloged files (V$DATAFILE_COPY, V$ARCHIVED_LOG)
```

**Decisão**: 

### 207 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:801` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      797          );
      798      "
      799  }
      800  
>>>   801  oracle_rman_print_transformation_plan() {
      802      if [[ ${#_RMAN_TRANS_KEYS[@]} -eq 0 ]]; then oracle_rman_init_transformation; fi
      803      log_block_start "TRANSFORMATION PLAN"
      804      printf "  %-4s | %-10s | %-40s -> %s\n" "ID" "TYPE" "SOURCE" "DESTINATION"
      805      echo "  ------------------------------------------------------------------------------------------------"
```

**Decisão**: 

### 208 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:853` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      849  # Notes:
      850  #   - Uses LOGDIR if defined (from session_init)
      851  #   - Falls back to /tmp if LOGDIR not set
      852  #   - File format: bash source-able (key="value" per line)
>>>   853  _rman_state_file() {
      854      # State no diretório pai (por SID) se LOGDIR tem subdir de sessão
      855      local base="${LOGDIR:-/tmp}"
      856      # Se LOGDIR termina com /YYYYMMDD_HHMMSS, usa o pai
      857      if [[ "${base}" =~ /[0-9]{8}_[0-9]{6}$ ]]; then
```

**Decisão**: 

### 209 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:917` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      913  # Notes:
      914  #   - Empty values are allowed
      915  #   - Values are double-quoted in file (bash source-safe)
      916  #   - Old value is completely replaced (not merged)
>>>   917  _rman_state_set() {
      918      local key="${1?ERROR: _rman_state_set requires key}"
      919      local value="${2:-}"
      920      local state_file
      921      state_file=$(_rman_state_file)
```

**Decisão**: 

### 210 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:960` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      956  #   - Uses grep + head -1 (first match if duplicates)
      957  #   - Extracts value between double quotes (cut -d'"' -f2)
      958  #   - Tolerates missing state file (returns default)
      959  #   - Performance: O(n) where n = lines in state file
>>>   960  _rman_state_get() {
      961      local key="${1?ERROR: _rman_state_get requires key}"
      962      local default="${2:-}"
      963      local state_file
      964      state_file=$(_rman_state_file)
```

**Decisão**: 

### 211 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/oracle_rman.sh:995` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      991  # Notes:
      992  #   - Checks {STEP}_COMPLETED variable
      993  #   - Value "1" means success, any other value means incomplete
      994  #   - Used by oracle_rman_exec_with_state for skip logic
>>>   995  _rman_state_step_completed() {
      996      local step="${1?ERROR: _rman_state_step_completed requires step name}"
      997      local completed
      998      completed=$(_rman_state_get "${step}_COMPLETED" "0")
      999      [[ "${completed}" == "1" ]]
```

**Decisão**: 

### 212 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/oracle_rman.sh:1062` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
     1058      shift 4
     1059  
     1060      local skip_if_done=1 force=0
     1061      while [[ $# -gt 0 ]]; do
>>>  1062          case "$1" in
     1063              --skip-if-done) skip_if_done=1 ;;
     1064              --force) force=1; skip_if_done=0 ;;
     1065              *) break ;;
     1066          esac
```

**Decisão**: 

### 213 · 🟡 MAJOR · CODE_SMELL · `shelldre:S1066`
**Local**: `lib/oracle_rman.sh:1072` · **Effort**: 5min

> Merge this if statement with the enclosing one.

```bash
     1068      done
     1069  
     1070      # Check if already completed (unless --force)
     1071      if [[ ${skip_if_done} -eq 1 && ${force} -eq 0 ]]; then
>>>  1072          if _rman_state_step_completed "${step_name}"; then
     1073              local prev_log
     1074              prev_log=$(_rman_state_get "${step_name}_LOG")
     1075              log_info "[SKIP] ${desc}: Already completed (log: ${prev_log})"
     1076              report_item "skip" "${desc}" "Already completed in previous run" 2>/dev/null || true
```

**Decisão**: 

### 214 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:43` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       39  #===============================================================================
       40  
       41  # queue_init - Initialize queue state
       42  # Usage: queue_init [max_concurrent]
>>>    43  queue_init() {
       44      QUEUE_MAX_CONCURRENT="${1:-4}"
       45      QUEUE_ACTIVE_COUNT=0
       46      QUEUE_PID_TO_TYPE=()
       47      QUEUE_PID_TO_INDEX=()
```

**Decisão**: 

### 215 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:53` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       49  }
       50  
       51  # queue_can_start - Check if queue has capacity
       52  # Usage: if queue_can_start; then ...
>>>    53  queue_can_start() {
       54      [[ ${QUEUE_ACTIVE_COUNT} -lt ${QUEUE_MAX_CONCURRENT} ]]
       55  }
       56  
       57  # queue_register_job - Register a background job
```

**Decisão**: 

### 216 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:59` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       55  }
       56  
       57  # queue_register_job - Register a background job
       58  # Usage: queue_register_job "$!" "export" "0" "parfile_name"
>>>    59  queue_register_job() {
       60      local pid="$1"
       61      local job_type="$2"
       62      local index="$3"
       63      local name="${4:-job_${index}}"
```

**Decisão**: 

### 217 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:73` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       69  }
       70  
       71  # queue_unregister_job - Remove job from tracking
       72  # Usage: queue_unregister_job "$pid"
>>>    73  queue_unregister_job() {
       74      local pid="$1"
       75      unset "QUEUE_PID_TO_TYPE[${pid}]"
       76      unset "QUEUE_PID_TO_INDEX[${pid}]"
       77      unset "QUEUE_PID_TO_NAME[${pid}]"
```

**Decisão**: 

### 218 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:99` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       95  }
       96  
       97  # queue_wait_all - Wait for all jobs to complete
       98  # Usage: queue_wait_all
>>>    99  queue_wait_all() {
      100      while [[ ${QUEUE_ACTIVE_COUNT} -gt 0 ]]; do
      101          local completed_pid
      102          completed_pid=$(queue_wait_any)
      103          [[ -n "${completed_pid}" ]] && queue_unregister_job "${completed_pid}"
```

**Decisão**: 

### 219 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:109` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      105  }
      106  
      107  # queue_get_job_info - Get info about a job
      108  # Usage: read -r type index name < <(queue_get_job_info "$pid")
>>>   109  queue_get_job_info() {
      110      local pid="$1"
      111      echo "${QUEUE_PID_TO_TYPE[${pid}]:-} ${QUEUE_PID_TO_INDEX[${pid}]:-} ${QUEUE_PID_TO_NAME[${pid}]:-}"
      112  }
      113  
```

**Decisão**: 

### 220 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:116` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      112  }
      113  
      114  # queue_active_pids - Get list of active PIDs
      115  # Usage: for pid in $(queue_active_pids); do ...
>>>   116  queue_active_pids() {
      117      echo "${!QUEUE_PID_TO_TYPE[@]}"
      118  }
      119  
      120  #===============================================================================
```

**Decisão**: 

### 221 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:127` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      123  
      124  # queue_run_parallel - Run commands in parallel with max concurrency
      125  # Usage: queue_run_parallel 4 command_callback "${items[@]}"
      126  # callback receives: index item
>>>   127  queue_run_parallel() {
      128      local max_concurrent="$1"
      129      local callback="$2"
      130      shift 2
      131      local items=("$@")
```

**Decisão**: 

### 222 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:192` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      188  #===============================================================================
      189  
      190  # queue_print_status - Print current queue status
      191  # Usage: queue_print_status "Export" 5 10
>>>   192  queue_print_status() {
      193      local phase="$1"
      194      local completed="$2"
      195      local total="$3"
      196  
```

**Decisão**: 

### 223 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:212` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      208  #===============================================================================
      209  
      210  # queue_mark_ready - Create ready marker file
      211  # Usage: queue_mark_ready "/path/to/markers" "job_name" "0"
>>>   212  queue_mark_ready() {
      213      local marker_dir="$1"
      214      local job_name="$2"
      215      local exit_code="${3:-0}"
      216  
```

**Decisão**: 

### 224 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:227` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      223  }
      224  
      225  # queue_wait_ready - Wait for ready marker
      226  # Usage: queue_wait_ready "/path/to/markers" "job_name" [interval]
>>>   227  queue_wait_ready() {
      228      local marker_dir="$1"
      229      local job_name="$2"
      230      local interval="${3:-5}"
      231  
```

**Decisão**: 

### 225 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/queue.sh:243` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      239  }
      240  
      241  # queue_is_ready - Check if job is ready (non-blocking)
      242  # Usage: if queue_is_ready "/path/to/markers" "job_name"; then ...
>>>   243  queue_is_ready() {
      244      local marker_dir="$1"
      245      local job_name="$2"
      246      [[ -f "${marker_dir}/${job_name}.READY" ]]
      247  }
```

**Decisão**: 

### 226 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:52` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       48  
       49  # on_err - Error trap handler for 'set -e' scripts
       50  # Usage: trap 'on_err $LINENO "$BASH_COMMAND"' ERR
       51  # Note: logging.sh is always loaded first, no fallback needed
>>>    52  on_err() {
       53      local exit_code=$?
       54      local line="$1"
       55      local cmd="$2"
       56      
```

**Decisão**: 

### 227 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:64` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       60  }
       61  
       62  # runtime_enable_err_trap - Enable error trap with on_err handler
       63  # Usage: runtime_enable_err_trap
>>>    64  runtime_enable_err_trap() {
       65      trap 'on_err $LINENO "$BASH_COMMAND"' ERR
       66  }
       67  
       68  #===============================================================================
```

**Decisão**: 

### 228 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:72` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       68  #===============================================================================
       69  # SECTION 2: Command Validation
       70  # need_cmd - Assert command exists or die
       71  # Usage: need_cmd sqlplus
>>>    72  need_cmd() {
       73      command -v "$1" >/dev/null 2>&1 || die "Comando nao encontrado: $1"
       74  }
       75  
       76  # require_cmds - Assert multiple commands exist
```

**Decisão**: 

### 229 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:73` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       69  # SECTION 2: Command Validation
       70  # need_cmd - Assert command exists or die
       71  # Usage: need_cmd sqlplus
       72  need_cmd() {
>>>    73      command -v "$1" >/dev/null 2>&1 || die "Comando nao encontrado: $1"
       74  }
       75  
       76  # require_cmds - Assert multiple commands exist
       77  # Usage: require_cmds sqlplus rman awk sed
```

**Decisão**: 

### 230 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:73` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       69  # SECTION 2: Command Validation
       70  # need_cmd - Assert command exists or die
       71  # Usage: need_cmd sqlplus
       72  need_cmd() {
>>>    73      command -v "$1" >/dev/null 2>&1 || die "Comando nao encontrado: $1"
       74  }
       75  
       76  # require_cmds - Assert multiple commands exist
       77  # Usage: require_cmds sqlplus rman awk sed
```

**Decisão**: 

### 231 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:78` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       74  }
       75  
       76  # require_cmds - Assert multiple commands exist
       77  # Usage: require_cmds sqlplus rman awk sed
>>>    78  require_cmds() {
       79      for c in "$@"; do
       80          need_cmd "${c}"
       81      done
       82  }
```

**Decisão**: 

### 232 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:86` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       82  }
       83  
       84  # has_cmd - Check if command exists (returns boolean)
       85  # Usage: has_cmd timeout && timeout 10 cmd || cmd
>>>    86  has_cmd() {
       87      command -v "$1" >/dev/null 2>&1
       88  }
       89  
       90  #===============================================================================
```

**Decisão**: 

### 233 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:87` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       83  
       84  # has_cmd - Check if command exists (returns boolean)
       85  # Usage: has_cmd timeout && timeout 10 cmd || cmd
       86  has_cmd() {
>>>    87      command -v "$1" >/dev/null 2>&1
       88  }
       89  
       90  #===============================================================================
       91  # SECTION 3: Validators
```

**Decisão**: 

### 234 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:96` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       92  #===============================================================================
       93  
       94  # rt_assert_nonempty - Assert variable is not empty
       95  # Usage: rt_assert_nonempty "VAR_NAME" "${VAR_VALUE}"
>>>    96  rt_assert_nonempty() {
       97      [[ -n "${2:-}" ]] || die "${1} vazio."
       98  }
       99  
      100  # rt_assert_abs_path - Assert path is absolute
```

**Decisão**: 

### 235 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:102` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       98  }
       99  
      100  # rt_assert_abs_path - Assert path is absolute
      101  # Usage: rt_assert_abs_path "CONFIG_PATH" "${CONFIG_PATH}"
>>>   102  rt_assert_abs_path() {
      103      [[ "${2}" == /* ]] || die "${1} deve ser absoluto: ${2}"
      104  }
      105  
      106  # rt_assert_dir_exists - Assert directory exists
```

**Decisão**: 

### 236 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:108` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      104  }
      105  
      106  # rt_assert_dir_exists - Assert directory exists
      107  # Usage: rt_assert_dir_exists "BACKUP_DIR" "${BACKUP_DIR}"
>>>   108  rt_assert_dir_exists() {
      109      [[ -d "${2}" ]] || die "${1} nao existe: ${2}"
      110  }
      111  
      112  # rt_assert_file_exists - Assert file exists
```

**Decisão**: 

### 237 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:114` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      110  }
      111  
      112  # rt_assert_file_exists - Assert file exists
      113  # Usage: rt_assert_file_exists "CONFIG_FILE" "${CONFIG_FILE}"
>>>   114  rt_assert_file_exists() {
      115      [[ -f "${2}" ]] || die "${1} nao existe: ${2}"
      116  }
      117  
      118  # rt_assert_enum - Assert value is one of allowed values
```

**Decisão**: 

### 238 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:131` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      127  }
      128  
      129  # rt_assert_bool01 - Assert value is 0 or 1
      130  # Usage: rt_assert_bool01 "ENABLED" "${ENABLED}"
>>>   131  rt_assert_bool01() {
      132      [[ "${2}" == "0" || "${2}" == "1" ]] || die "${1} invalido: '${2}' (use 0|1)"
      133  }
      134  
      135  # rt_assert_uint - Assert value is unsigned integer
```

**Decisão**: 

### 239 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:137` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      133  }
      134  
      135  # rt_assert_uint - Assert value is unsigned integer
      136  # Usage: rt_assert_uint "COUNT" "${COUNT}"
>>>   137  rt_assert_uint() {
      138      [[ "${2}" =~ ^[0-9]+$ ]] || die "${1} invalido: '${2}' (deve ser inteiro)"
      139  }
      140  
      141  # rt_assert_sid_token - Assert value is valid SID token
```

**Decisão**: 

### 240 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:143` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      139  }
      140  
      141  # rt_assert_sid_token - Assert value is valid SID token
      142  # Usage: rt_assert_sid_token "SID" "${SID}"
>>>   143  rt_assert_sid_token() {
      144      [[ "${2}" =~ ^[A-Za-z0-9_]+$ ]] || die "${1} invalido: '${2}' ([A-Za-z0-9_])"
      145  }
      146  
      147  # rt_assert_regex - Assert value matches regex pattern
```

**Decisão**: 

### 241 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:149` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      145  }
      146  
      147  # rt_assert_regex - Assert value matches regex pattern
      148  # Usage: rt_assert_regex "EMAIL" "${EMAIL}" '^[a-z]+@[a-z]+\.[a-z]+$'
>>>   149  rt_assert_regex() {
      150      local name="$1" val="$2" pattern="$3"
      151      [[ "${val}" =~ ${pattern} ]] || die "${1} invalido: '${val}' (pattern: ${pattern})"
      152  }
      153  
```

**Decisão**: 

### 242 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:180` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      176  #===============================================================================
      177  
      178  # runtime_lock_file - Acquire exclusive lock via file
      179  # Usage: runtime_lock_file "/tmp/myapp.lock"
>>>   180  runtime_lock_file() {
      181      local lf="$1"
      182      mkdir -p "$(dirname "${lf}")"
      183      if [[ -f "${lf}" ]]; then
      184          local p
```

**Decisão**: 

### 243 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:198` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      194  }
      195  
      196  # runtime_unlock_file - Release lock file
      197  # Usage: runtime_unlock_file "/tmp/myapp.lock"
>>>   198  runtime_unlock_file() {
      199      rm -f "$1"
      200  }
      201  
      202  #===============================================================================
```

**Decisão**: 

### 244 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:199` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      195  
      196  # runtime_unlock_file - Release lock file
      197  # Usage: runtime_unlock_file "/tmp/myapp.lock"
      198  runtime_unlock_file() {
>>>   199      rm -f "$1"
      200  }
      201  
      202  #===============================================================================
      203  # SECTION 6: Retry & Timeout
```

**Decisão**: 

### 245 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:227` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      223  }
      224  
      225  # runtime_timeout - Run command with timeout (if available)
      226  # Usage: runtime_timeout SECONDS command args...
>>>   227  runtime_timeout() {
      228      local seconds="$1"
      229      shift
      230      has_cmd timeout && timeout "${seconds}" "$@" || "$@"
      231  }
```

**Decisão**: 

### 246 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:239` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      235  #===============================================================================
      236  
      237  # runtime_fs_available_gb - Get available space in GB
      238  # Usage: avail=$(runtime_fs_available_gb /path)
>>>   239  runtime_fs_available_gb() {
      240      df -PB1 "$1" 2>/dev/null | awk 'NR==2{print int($4/1024/1024/1024)}'
      241  }
      242  
      243  # runtime_fs_used_percent - Get used space percentage
```

**Decisão**: 

### 247 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:240` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      236  
      237  # runtime_fs_available_gb - Get available space in GB
      238  # Usage: avail=$(runtime_fs_available_gb /path)
      239  runtime_fs_available_gb() {
>>>   240      df -PB1 "$1" 2>/dev/null | awk 'NR==2{print int($4/1024/1024/1024)}'
      241  }
      242  
      243  # runtime_fs_used_percent - Get used space percentage
      244  # Usage: used=$(runtime_fs_used_percent /path)
```

**Decisão**: 

### 248 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:245` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      241  }
      242  
      243  # runtime_fs_used_percent - Get used space percentage
      244  # Usage: used=$(runtime_fs_used_percent /path)
>>>   245  runtime_fs_used_percent() {
      246      df -P "$1" 2>/dev/null | awk 'NR==2{gsub(/%/,"",$5); print $5}'
      247  }
      248  
      249  # runtime_ensure_dir - Create directory if not exists
```

**Decisão**: 

### 249 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:246` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      242  
      243  # runtime_fs_used_percent - Get used space percentage
      244  # Usage: used=$(runtime_fs_used_percent /path)
      245  runtime_fs_used_percent() {
>>>   246      df -P "$1" 2>/dev/null | awk 'NR==2{gsub(/%/,"",$5); print $5}'
      247  }
      248  
      249  # runtime_ensure_dir - Create directory if not exists
      250  # Usage: runtime_ensure_dir "/path/to/dir"
```

**Decisão**: 

### 250 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:251` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      247  }
      248  
      249  # runtime_ensure_dir - Create directory if not exists
      250  # Usage: runtime_ensure_dir "/path/to/dir"
>>>   251  runtime_ensure_dir() {
      252      [[ -d "$1" ]] || mkdir -p "$1"
      253  }
      254  
      255  # runtime_backup_file - Create timestamped backup of file
```

**Decisão**: 

### 251 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:252` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      248  
      249  # runtime_ensure_dir - Create directory if not exists
      250  # Usage: runtime_ensure_dir "/path/to/dir"
      251  runtime_ensure_dir() {
>>>   252      [[ -d "$1" ]] || mkdir -p "$1"
      253  }
      254  
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
```

**Decisão**: 

### 252 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:252` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      248  
      249  # runtime_ensure_dir - Create directory if not exists
      250  # Usage: runtime_ensure_dir "/path/to/dir"
      251  runtime_ensure_dir() {
>>>   252      [[ -d "$1" ]] || mkdir -p "$1"
      253  }
      254  
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
```

**Decisão**: 

### 253 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:258` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      254  
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
      257  # Note: Always returns 0 (no-op if file doesn't exist)
>>>   258  runtime_backup_file() {
      259      [[ -f "$1" ]] && cp "$1" "$1.bak_$(date +%Y%m%d_%H%M%S)" || true
      260  }
      261  
      262  #===============================================================================
```

**Decisão**: 

### 254 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:259` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
      257  # Note: Always returns 0 (no-op if file doesn't exist)
      258  runtime_backup_file() {
>>>   259      [[ -f "$1" ]] && cp "$1" "$1.bak_$(date +%Y%m%d_%H%M%S)" || true
      260  }
      261  
      262  #===============================================================================
      263  # SECTION 8: Time Utilities
```

**Decisão**: 

### 255 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:259` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
      257  # Note: Always returns 0 (no-op if file doesn't exist)
      258  runtime_backup_file() {
>>>   259      [[ -f "$1" ]] && cp "$1" "$1.bak_$(date +%Y%m%d_%H%M%S)" || true
      260  }
      261  
      262  #===============================================================================
      263  # SECTION 8: Time Utilities
```

**Decisão**: 

### 256 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:259` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      255  # runtime_backup_file - Create timestamped backup of file
      256  # Usage: runtime_backup_file "/path/to/file"
      257  # Note: Always returns 0 (no-op if file doesn't exist)
      258  runtime_backup_file() {
>>>   259      [[ -f "$1" ]] && cp "$1" "$1.bak_$(date +%Y%m%d_%H%M%S)" || true
      260  }
      261  
      262  #===============================================================================
      263  # SECTION 8: Time Utilities
```

**Decisão**: 

### 257 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:268` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      264  #===============================================================================
      265  
      266  # runtime_format_duration - Format seconds as human-readable duration
      267  # Usage: echo "Elapsed: $(runtime_format_duration 3665)"  # "1h 1m 5s"
>>>   268  runtime_format_duration() {
      269      local s="$1"
      270      local h=$((s / 3600))
      271      local m=$(((s % 3600) / 60))
      272      local sec=$((s % 60))
```

**Decisão**: 

### 258 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:284` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      280  }
      281  
      282  # runtime_elapsed_since - Calculate seconds elapsed since timestamp
      283  # Usage: start=$(date +%s); ...; elapsed=$(runtime_elapsed_since $start)
>>>   284  runtime_elapsed_since() {
      285      echo $(($(date +%s) - $1))
      286  }
      287  
      288  #===============================================================================
```

**Decisão**: 

### 259 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `lib/runtime.sh:285` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      281  
      282  # runtime_elapsed_since - Calculate seconds elapsed since timestamp
      283  # Usage: start=$(date +%s); ...; elapsed=$(runtime_elapsed_since $start)
      284  runtime_elapsed_since() {
>>>   285      echo $(($(date +%s) - $1))
      286  }
      287  
      288  #===============================================================================
      289  # SECTION 9: Command Execution with Logging
```

**Decisão**: 

### 260 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:395` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      391  # The callback receives the temp file path as first argument
      392  # Example:
      393  #   my_func() { local tmpfile="$1"; echo "test" > "$tmpfile"; cat "$tmpfile"; }
      394  #   runtime_with_tempfile my_func
>>>   395  runtime_with_tempfile() {
      396      local __callback="$1"
      397      shift
      398      local __tmpfile
      399      __tmpfile=$(mktemp)
```

**Decisão**: 

### 261 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:412` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      408  
      409  # runtime_with_tempdir - Execute callback with auto-cleanup temp directory
      410  # Usage: runtime_with_tempdir callback_func [callback_args...]
      411  # The callback receives the temp dir path as first argument
>>>   412  runtime_with_tempdir() {
      413      local __callback="$1"
      414      shift
      415      local __tmpdir
      416      __tmpdir=$(mktemp -d)
```

**Decisão**: 

### 262 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:427` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      423  
      424  # runtime_mktemp - Create temp file and register for cleanup at EXIT
      425  # Usage: tmpfile=$(runtime_mktemp)
      426  # Note: File is automatically cleaned up when script exits
>>>   427  runtime_mktemp() {
      428      local __tmpfile
      429      __tmpfile=$(mktemp)
      430      # shellcheck disable=SC2064  # Intentional: expand __tmpfile NOW
      431      trap "rm -f '${__tmpfile}'" EXIT
```

**Decisão**: 

### 263 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/runtime.sh:438` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      434  
      435  # runtime_mktemp_dir - Create temp directory and register for cleanup at EXIT
      436  # Usage: tmpdir=$(runtime_mktemp_dir)
      437  # Note: Directory is automatically cleaned up when script exits
>>>   438  runtime_mktemp_dir() {
      439      local __tmpdir
      440      __tmpdir=$(mktemp -d)
      441      # shellcheck disable=SC2064  # Intentional: expand __tmpdir NOW
      442      trap "rm -rf '${__tmpdir}'" EXIT
```

**Decisão**: 

### 264 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:61` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       57  
       58  # session_generate_id - Generate unique session ID
       59  # Usage: session_generate_id
       60  # Returns: YYYYMMDD_HHMMSS format string on stdout
>>>    61  session_generate_id() {
       62      date +%Y%m%d_%H%M%S
       63  }
       64  
       65  # session_init - Initialize session with logs directory
```

**Decisão**: 

### 265 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:74` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       70  # Exports:
       71  #   SESSION_ID: Generated session identifier
       72  #   SESSION_DIR: Full path to session log directory
       73  #   SESSION_LOG: Full path to main session log file
>>>    74  session_init() {
       75      local logs_base="$1"
       76      local prefix="${2:-session}"
       77  
       78      SESSION_ID=$(session_generate_id)
```

**Decisão**: 

### 266 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:102` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
       98  #     "ORACLE_SID=PROD" "TARGET_SID=RES"
       99  # Exports:
      100  #   SESSION_ID: Generated session identifier
      101  #   LOGDIR: Full log directory path
>>>   102  session_init_with_report() {
      103      local script_name="${1?ERROR: session_init_with_report requires script_name}"
      104      local title="${2?ERROR: session_init_with_report requires title}"
      105      local logdir_pattern="${3?ERROR: session_init_with_report requires logdir_pattern}"
      106      shift 3
```

**Decisão**: 

### 267 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:137` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      133  
      134  # session_get_current - Get current session ID
      135  # Usage: session_get_current
      136  # Returns: Current SESSION_ID on stdout
>>>   137  session_get_current() {
      138      echo "${SESSION_ID}"
      139  }
      140  
      141  # session_get_dir - Get session directory
```

**Decisão**: 

### 268 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:144` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      140  
      141  # session_get_dir - Get session directory
      142  # Usage: session_get_dir
      143  # Returns: Current SESSION_DIR on stdout
>>>   144  session_get_dir() {
      145      echo "${SESSION_DIR}"
      146  }
      147  
      148  # session_get_log - Get session log file path
```

**Decisão**: 

### 269 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:151` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      147  
      148  # session_get_log - Get session log file path
      149  # Usage: session_get_log
      150  # Returns: Current SESSION_LOG on stdout
>>>   151  session_get_log() {
      152      echo "${SESSION_LOG}"
      153  }
      154  
      155  # session_export_vars - Export session variables to environment
```

**Decisão**: 

### 270 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7682`
**Local**: `lib/session.sh:158` · **Effort**: 2min

> Add an explicit return statement at the end of the function.

```bash
      154  
      155  # session_export_vars - Export session variables to environment
      156  # Usage: session_export_vars
      157  # Exports all session variables (SESSION_ID, SESSION_DIR, SESSION_LOG)
>>>   158  session_export_vars() {
      159      export SESSION_ID SESSION_DIR SESSION_LOG
      160  }
```

**Decisão**: 

### 271 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `migrate_v2.sh:132` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      128  }
      129  
      130  mig_parse_arguments() {
      131      while [[ $# -gt 0 ]]; do
>>>   132          case $1 in
      133              --no-scn)
      134                  USE_FLASHBACK_SCN=0
      135                  shift
      136                  ;;
```

**Decisão**: 

### 272 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `migrate_v2.sh:150` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      146                  USE_DUMPFILES=0
      147                  shift
      148                  ;;
      149              --max-concurrent)
>>>   150                  [[ $# -lt 2 ]] && die "Option $1 requires an argument"
      151                  MAX_CONCURRENT_PROCESSES="${2?ERROR: --max-concurrent requires value}"
      152                  shift 2
      153                  ;;
      154              --parallel)
```

**Decisão**: 

### 273 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `migrate_v2.sh:155` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      151                  MAX_CONCURRENT_PROCESSES="${2?ERROR: --max-concurrent requires value}"
      152                  shift 2
      153                  ;;
      154              --parallel)
>>>   155                  [[ $# -lt 2 ]] && die "Option $1 requires an argument"
      156                  DP_PARALLEL_DEGREE="${2?ERROR: --parallel requires value}"
      157                  shift 2
      158                  ;;
      159              --keep-dumpfiles)
```

**Decisão**: 

### 274 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `migrate_v2.sh:180` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      176              --help|-h)
      177                  mig_show_help
      178                  ;;
      179              *)
>>>   180                  die "Unknown parameter: $1. Use --help for options."
      181                  ;;
      182          esac
      183      done
      184  }
```

**Decisão**: 

### 275 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `restore.sh:770` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      766  # ARGUMENT PARSING
      767  #===============================================================================
      768  parse_args() {
      769      while [[ $# -gt 0 ]]; do
>>>   770          case "$1" in
      771              --continue|-c)
      772                  CONTINUE_MODE=1
      773                  shift
      774                  ;;
```

**Decisão**: 

### 276 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `restore.sh:856` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      852  EOF
      853                  exit 0
      854                  ;;
      855              *)
>>>   856                  die "Unknown option: $1. Use --help for usage."
      857                  ;;
      858          esac
      859      done
      860  }
```

**Decisão**: 

### 277 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/fixtures/generate_fixtures.sh:27` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       23  GREEN='\033[0;32m'
       24  YELLOW='\033[1;33m'
       25  NC='\033[0m'
       26  
>>>    27  log_info() { echo -e "${GREEN}[INFO]${NC} $1"; }
       28  log_warn() { echo -e "${YELLOW}[WARN]${NC} $1"; }
       29  log_error() { echo -e "${RED}[ERROR]${NC} $1"; }
       30  
       31  #===============================================================================
```

**Decisão**: 

### 278 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/fixtures/generate_fixtures.sh:28` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       24  YELLOW='\033[1;33m'
       25  NC='\033[0m'
       26  
       27  log_info() { echo -e "${GREEN}[INFO]${NC} $1"; }
>>>    28  log_warn() { echo -e "${YELLOW}[WARN]${NC} $1"; }
       29  log_error() { echo -e "${RED}[ERROR]${NC} $1"; }
       30  
       31  #===============================================================================
       32  # Environment Setup
```

**Decisão**: 

### 279 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/fixtures/generate_fixtures.sh:29` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
       25  NC='\033[0m'
       26  
       27  log_info() { echo -e "${GREEN}[INFO]${NC} $1"; }
       28  log_warn() { echo -e "${YELLOW}[WARN]${NC} $1"; }
>>>    29  log_error() { echo -e "${RED}[ERROR]${NC} $1"; }
       30  
       31  #===============================================================================
       32  # Environment Setup
       33  #===============================================================================
```

**Decisão**: 

### 280 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/fixtures/generate_fixtures.sh:29` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       25  NC='\033[0m'
       26  
       27  log_info() { echo -e "${GREEN}[INFO]${NC} $1"; }
       28  log_warn() { echo -e "${YELLOW}[WARN]${NC} $1"; }
>>>    29  log_error() { echo -e "${RED}[ERROR]${NC} $1"; }
       30  
       31  #===============================================================================
       32  # Environment Setup
       33  #===============================================================================
```

**Decisão**: 

### 281 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/fixtures/generate_fixtures.sh:270` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
      266      local force=0
      267  
      268      # Parse arguments
      269      while [[ $# -gt 0 ]]; do
>>>   270          case "$1" in
      271              --force) force=1; shift ;;
      272              -h|--help)
      273                  echo "Usage: $0 [--force]"
      274                  echo "  --force    Overwrite existing fixtures without prompting"
```

**Decisão**: 

### 282 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/lib/test_helpers.sh:58` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
       54          echo "[PASS] $test_name (correctly failed)"
       55          TESTS_PASSED=$((TESTS_PASSED + 1))
       56          return 0
       57      else
>>>    58          echo "[FAIL] $test_name (expected error with '$expected_msg', got: $error_output)"
       59          TESTS_FAILED=$((TESTS_FAILED + 1))
       60          FAILED_TEST_NAMES+=("$test_name")
       61          return 1
       62      fi
```

**Decisão**: 

### 283 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/run_all_tests.sh:79` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
       75          if bash -n "${PARENT_DIR}/${script}" 2>/dev/null; then
       76              echo "[PASS] Syntax OK: ${script}"
       77              syntax_ok=$((syntax_ok + 1))
       78          else
>>>    79              echo "[FAIL] Syntax ERROR: ${script}"
       80              syntax_fail=$((syntax_fail + 1))
       81              FAILED_TESTS+=("Syntax: ${script}")
       82          fi
       83      else
```

**Decisão**: 

### 284 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/run_all_tests.sh:96` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
       92          if bash -n "${PARENT_DIR}/${script}" 2>/dev/null; then
       93              echo "[PASS] Syntax OK: ${script}"
       94              syntax_ok=$((syntax_ok + 1))
       95          else
>>>    96              echo "[FAIL] Syntax ERROR: ${script}"
       97              syntax_fail=$((syntax_fail + 1))
       98              FAILED_TESTS+=("Syntax: ${script}")
       99          fi
      100      else
```

**Decisão**: 

### 285 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/run_all_tests.sh:632` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
      628          if bash -n "${script}" 2>/dev/null; then
      629              echo "[PASS] Syntax OK: examples/$(basename "${script}")"
      630              examples_ok=$((examples_ok + 1))
      631          else
>>>   632              echo "[FAIL] Syntax ERROR: examples/$(basename "${script}")"
      633              examples_fail=$((examples_fail + 1))
      634              FAILED_TESTS+=("Syntax: examples/$(basename "${script}")")
      635          fi
      636      fi
```

**Decisão**: 

### 286 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/test_core.sh:287` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
      283  #===============================================================================
      284  
      285  echo
      286  echo "========================================"
>>>   287  echo "  Phase 7: Error Handling Tests"
      288  echo "========================================"
      289  echo
      290  
      291  run_test_expect_fail "core_load fails for unknown module" bash -c "
```

**Decisão**: 

### 287 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/test_error_injection.sh:22` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
       18  
       19  setup_test_env
       20  
       21  echo "========================================"
>>>    22  echo "  Phase 5: Error Injection Tests"
       23  echo "========================================"
       24  echo ""
       25  
       26  #===============================================================================
```

**Decisão**: 

### 288 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/test_queue.sh:302` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
      298  #===============================================================================
      299  # SECTION 5: Error Handling & Propagation
      300  #===============================================================================
      301  
>>>   302  echo "SECTION 5: Error Handling"
      303  echo ""
      304  
      305  # Test 16: Error propagation from failed job
      306  run_test "queue_run_parallel propagates job failures" '
```

**Decisão**: 

### 289 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_restore.sh:29` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       25  YELLOW='\033[1;33m'
       26  NC='\033[0m'
       27  
       28  pass() {
>>>    29      echo -e "${GREEN}[PASS]${NC} $1"
       30      PASS=$((PASS + 1))
       31  }
       32  
       33  fail() {
```

**Decisão**: 

### 290 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_restore.sh:34` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       30      PASS=$((PASS + 1))
       31  }
       32  
       33  fail() {
>>>    34      echo -e "${RED}[FAIL]${NC} $1"
       35      FAIL=$((FAIL + 1))
       36  }
       37  
       38  skip() {
```

**Decisão**: 

### 291 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7679`
**Local**: `tests/test_restore.sh:39` · **Effort**: 5min

> Assign this positional parameter to a local variable.

```bash
       35      FAIL=$((FAIL + 1))
       36  }
       37  
       38  skip() {
>>>    39      echo -e "${YELLOW}[SKIP]${NC} $1"
       40  }
       41  
       42  #===============================================================================
       43  # Test Environment Setup
```

**Decisão**: 

### 292 · 🟡 MAJOR · CODE_SMELL · `shelldre:S7677`
**Local**: `tests/test_rman_integration.sh:331` · **Effort**: 5min

> Redirect this error message to stderr (>&2).

```bash
      327      if _rman_state_load; then
      328          echo -e "${GREEN}[PASS]${NC} State corruption: Empty file handled"
      329          PASS=$((PASS + 1))
      330      else
>>>   331          echo -e "${GREEN}[PASS]${NC} State corruption: Empty file returns error (acceptable)"
      332          PASS=$((PASS + 1))
      333      fi
      334  
      335      # Test 4c: Partial state (missing values)
```

**Decisão**: 

### 293 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `examples/example_rman_catalog.sh:167` · **Effort**: 4min

> Define a constant instead of using the literal '--- Content ---' 4 times.

```bash
      163  list archivelog all;
      164  EOF
      165  
      166  log "Generated: ${REPORT_RCV}"
>>>   167  echo "--- Content ---"
      168  cat "${REPORT_RCV}" | sed 's/^/  /'
      169  echo "---------------"
      170  
      171  #===============================================================================
```

**Decisão**: 

### 294 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `examples/example_rman_catalog.sh:168` · **Effort**: 4min

> Define a constant instead of using the literal 's/^/  /' 6 times.

```bash
      164  EOF
      165  
      166  log "Generated: ${REPORT_RCV}"
      167  echo "--- Content ---"
>>>   168  cat "${REPORT_RCV}" | sed 's/^/  /'
      169  echo "---------------"
      170  
      171  #===============================================================================
      172  # HOW TO EXECUTE (NOT DONE HERE)
```

**Decisão**: 

### 295 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `examples/example_rman_catalog.sh:169` · **Effort**: 4min

> Define a constant instead of using the literal '---------------' 4 times.

```bash
      165  
      166  log "Generated: ${REPORT_RCV}"
      167  echo "--- Content ---"
      168  cat "${REPORT_RCV}" | sed 's/^/  /'
>>>   169  echo "---------------"
      170  
      171  #===============================================================================
      172  # HOW TO EXECUTE (NOT DONE HERE)
      173  #===============================================================================
```

**Decisão**: 

### 296 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `keyring.sh:287` · **Effort**: 4min

> Define a constant instead of using the literal 'Error: Environment name required' 6 times.

```bash
      283  }
      284  
      285  cmd_wallet_delete() {
      286      local name="${1:-}"
>>>   287      [[ -z "${name}" ]] && { echo "Error: Environment name required" >&2; exit 1; }
      288  
      289      local wallet_dir="${WALLET_BASE:-${HOME}/.wallets}/${name}"
      290      oracle_config_wallet_delete "${wallet_dir}"
      291  }
```

**Decisão**: 

### 297 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/config.sh:560` · **Effort**: 4min

> Define a constant instead of using the literal 'Credentials' 5 times.

```bash
      556          return 1
      557      fi
      558  
      559      source="prompt"
>>>   560      report_track_item "warn" "Credentials" "interactive prompt"
      561      return 0
      562  }
      563  
      564  # config_require_secret - Get a secret value (from keyring or prompt)
```

**Decisão**: 

### 298 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/config_defaults.sh:147` · **Effort**: 4min

> Define a constant instead of using the literal 'string' 7 times.

```bash
      143  # OCI schemas (required if USE_DUMPFILES=1)
      144  config_register_schema "OCI_NAMESPACE" "string" "0" "" ""
      145  config_register_schema "OCI_BUCKET_NAME" "string" "0" "" ""
      146  config_register_schema "OCI_EXPORT_CREDENTIAL" "string" "0" "" ""
>>>   147  config_register_schema "OCI_IMPORT_CREDENTIAL" "string" "0" "" ""
      148  
      149  # Validation schemas
      150  config_register_schema "VALIDATE_CONNECTIVITY" "bool" "0" "1" ""
      151  config_register_schema "VALIDATE_NETWORK_LINK" "bool" "0" "1" ""
```

**Decisão**: 

### 299 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/core.sh:86` · **Effort**: 4min

> Define a constant instead of using the literal 'runtime' 12 times.

```bash
       82  core_register_module "oracle_instance" "oracle_instance.sh" "oracle_core" "oracle_cluster" "runtime"
       83  core_register_module "oracle_sql" "oracle_sql.sh" "oracle_core" "runtime"
       84  core_register_module "oracle_datapump" "oracle_datapump.sh" "oracle_core" "oracle_sql" "config" "queue" "report"
       85  core_register_module "oracle_rman" "oracle_rman.sh" "oracle_core" "oracle_sql" "runtime"
>>>    86  core_register_module "oracle_oci" "oracle_oci.sh" "oracle_core" "runtime"
       87  # Oracle unified loader (loads all core Oracle modules)
       88  core_register_module "oracle" "oracle.sh" "oracle_core" "oracle_env" "oracle_config" "oracle_cluster" "oracle_instance" "oracle_sql"
       89  
       90  #===============================================================================
```

**Decisão**: 

### 300 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/core.sh:88` · **Effort**: 4min

> Define a constant instead of using the literal 'oracle_sql' 4 times.

```bash
       84  core_register_module "oracle_datapump" "oracle_datapump.sh" "oracle_core" "oracle_sql" "config" "queue" "report"
       85  core_register_module "oracle_rman" "oracle_rman.sh" "oracle_core" "oracle_sql" "runtime"
       86  core_register_module "oracle_oci" "oracle_oci.sh" "oracle_core" "runtime"
       87  # Oracle unified loader (loads all core Oracle modules)
>>>    88  core_register_module "oracle" "oracle.sh" "oracle_core" "oracle_env" "oracle_config" "oracle_cluster" "oracle_instance" "oracle_sql"
       89  
       90  #===============================================================================
       91  # MODULE LOADING FUNCTIONS
       92  #===============================================================================
```

**Decisão**: 

### 301 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/core.sh:88` · **Effort**: 4min

> Define a constant instead of using the literal 'oracle_core' 10 times.

```bash
       84  core_register_module "oracle_datapump" "oracle_datapump.sh" "oracle_core" "oracle_sql" "config" "queue" "report"
       85  core_register_module "oracle_rman" "oracle_rman.sh" "oracle_core" "oracle_sql" "runtime"
       86  core_register_module "oracle_oci" "oracle_oci.sh" "oracle_core" "runtime"
       87  # Oracle unified loader (loads all core Oracle modules)
>>>    88  core_register_module "oracle" "oracle.sh" "oracle_core" "oracle_env" "oracle_config" "oracle_cluster" "oracle_instance" "oracle_sql"
       89  
       90  #===============================================================================
       91  # MODULE LOADING FUNCTIONS
       92  #===============================================================================
```

**Decisão**: 

### 302 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/core.sh:216` · **Effort**: 5min

> Remove the unused local variable 'rec_stack'.

```bash
      212  # Returns: 0 if valid, 1 if cycles detected
      213  core_validate_module_graph() {
      214      local name
      215      local visited=()
>>>   216      local rec_stack=()
      217      
      218      # Simple cycle detection using DFS (nested function)
      219      # shellcheck disable=SC2034
      220      check_cycle() {
```

**Decisão**: 

### 303 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/core.sh:254` · **Effort**: 5min

> Remove the unused local variable 'pattern'.

```bash
      250      }
      251      
      252      # Check all modules
      253      for name in "${!CORE_MODULES[@]}"; do
>>>   254          local pattern=" ${name} "
      255          if [[ -z "${visited[*]}" ]] || [[ ! " ${visited[*]} " =~ ${pattern} ]]; then
      256              check_cycle "${name}" || {
      257                  warn "Circular dependency detected involving module: ${name}"
      258                  return 1
```

**Decisão**: 

### 304 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/keyring.sh:425` · **Effort**: 4min

> Define a constant instead of using the literal 'Keyring not open' 5 times.

```bash
      421      local env_name="$1"
      422      rt_assert_nonempty "env_name" "${env_name}"
      423  
      424      if ! keyring_is_open; then
>>>   425          log_error "Keyring not open"
      426          return 1
      427      fi
      428  
      429      _KEYRING_DATA=$(echo "${_KEYRING_DATA}" | jq \
```

**Decisão**: 

### 305 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/keyring.sh:446` · **Effort**: 4min

> Define a constant instead of using the literal 'env_name' 5 times.

```bash
      442  #        eval $(keyring_env_export "env_name")
      443  # Returns: Shell export statements via stdout
      444  keyring_env_export() {
      445      local env_name="$1"
>>>   446      rt_assert_nonempty "env_name" "${env_name}"
      447  
      448      if ! keyring_is_open; then
      449          # Try to open
      450          if ! keyring_open; then
```

**Decisão**: 

### 306 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/keyring.sh:457` · **Effort**: 4min

> Define a constant instead of using the literal 'password' 6 times.

```bash
      453      fi
      454  
      455      local user password tns dbid
      456      user=$(keyring_env_get "${env_name}" "user") || return 1
>>>   457      password=$(keyring_env_get "${env_name}" "password") || return 1
      458      tns=$(keyring_env_get "${env_name}" "tns") || return 1
      459      dbid=$(keyring_env_get "${env_name}" "dbid")
      460  
      461      # Export to current shell if not in subshell mode
```

**Decisão**: 

### 307 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_cluster.sh:229` · **Effort**: 4min

> Define a constant instead of using the literal 'RAC Detection' 4 times.

```bash
      225      fi
      226  
      227      _ORACLE_CLUSTER_IS_RAC="0"
      228      log_debug "[RAC] Database is single instance"
>>>   229      report_track_item "ok" "RAC Detection" "Single instance database"
      230      report_track_step_done 0 "Single instance database"
      231      report_track_metric "cluster_rac" "0" "set"
      232      return 1
      233  }
```

**Decisão**: 

### 308 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_cluster.sh:231` · **Effort**: 4min

> Define a constant instead of using the literal 'cluster_rac' 4 times.

```bash
      227      _ORACLE_CLUSTER_IS_RAC="0"
      228      log_debug "[RAC] Database is single instance"
      229      report_track_item "ok" "RAC Detection" "Single instance database"
      230      report_track_step_done 0 "Single instance database"
>>>   231      report_track_metric "cluster_rac" "0" "set"
      232      return 1
      233  }
      234  
      235  # oracle_cluster_clear_cache - Clear detection cache
```

**Decisão**: 

### 309 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_cluster.sh:500` · **Effort**: 4min

> Define a constant instead of using the literal 'db_name' 4 times.

```bash
      496              *) shift ;;
      497          esac
      498      done
      499  
>>>   500      rt_assert_nonempty "db_name" "${db_name}"
      501  
      502      if ! oracle_cluster_detect; then
      503          warn "Clusterware not available, cannot use srvctl"
      504          return 1
```

**Decisão**: 

### 310 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_cluster.sh:503` · **Effort**: 4min

> Define a constant instead of using the literal 'Clusterware not available, cannot use srvctl' 4 times.

```bash
      499  
      500      rt_assert_nonempty "db_name" "${db_name}"
      501  
      502      if ! oracle_cluster_detect; then
>>>   503          warn "Clusterware not available, cannot use srvctl"
      504          return 1
      505      fi
      506  
      507      local srvctl_path
```

**Decisão**: 

### 311 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_cluster.sh:511` · **Effort**: 4min

> Define a constant instead of using the literal 'srvctl not found' 4 times.

```bash
      507      local srvctl_path
      508      srvctl_path="$(oracle_cluster_get_srvctl)"
      509      
      510      if [[ -z "${srvctl_path}" ]]; then
>>>   511          die "srvctl not found"
      512      fi
      513  
      514      oracle_core_exec "Stop database ${db_name} (${stop_option})" \
      515          "${srvctl_path}" stop database -d "${db_name}" -o "${stop_option}"
```

**Decisão**: 

### 312 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_core.sh:238` · **Effort**: 4min

> Define a constant instead of using the literal 'ORACLE_HOME' 4 times.

```bash
      234  # Usage: oracle_core_print_env
      235  oracle_core_print_env() {
      236      echo
      237      echo "==================== Oracle Environment ===================="
>>>   238      runtime_print_kv "ORACLE_HOME" "${ORACLE_HOME:-<not set>}"
      239      runtime_print_kv "ORACLE_BASE" "${ORACLE_BASE:-<not set>}"
      240      runtime_print_kv "ORACLE_SID" "${ORACLE_SID:-<not set>}"
      241      runtime_print_kv "ORACLE_UNQNAME" "${ORACLE_UNQNAME:-<not set>}"
      242      runtime_print_kv "TNS_ADMIN" "${TNS_ADMIN:-<not set>}"
```

**Decisão**: 

### 313 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_datapump.sh:571` · **Effort**: 4min

> Define a constant instead of using the literal 'connection' 4 times.

```bash
      567      local credential="$4"
      568      local log_file="$5"
      569      local metadata_only="${6:-0}"
      570  
>>>   571      rt_assert_nonempty "connection" "${connection}"
      572      rt_assert_file_exists "parfile" "${parfile}"
      573      rt_assert_nonempty "dumpfile_url" "${dumpfile_url}"
      574      rt_assert_nonempty "credential" "${credential}"
      575      rt_assert_nonempty "log_file" "${log_file}"
```

**Decisão**: 

### 314 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_datapump.sh:852` · **Effort**: 4min

> Define a constant instead of using the literal 'dp_scn' 4 times.

```bash
      848      report_track_step "Starting parallel import of ${total} parfiles"
      849      report_track_meta "dp_network_link" "${network_link}"
      850      report_track_meta "dp_max_concurrent" "${max_concurrent}"
      851      report_track_meta "dp_total_parfiles" "${total}"
>>>   852      [[ -n "${scn}" ]] && report_track_meta "dp_scn" "${scn}"
      853  
      854      log_info "Starting parallel import of ${total} parfiles (max concurrent: ${max_concurrent})"
      855  
      856      # Define callback for queue_run_parallel
```

**Decisão**: 

### 315 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_env.sh:400` · **Effort**: 4min

> Define a constant instead of using the literal '<not found>' 4 times.

```bash
      396      echo "==================== Binaries ===================="
      397      runtime_print_kv "sqlplus" "$(oracle_core_get_binary sqlplus || echo '<not found>')"
      398      runtime_print_kv "rman" "$(oracle_core_get_binary rman || echo '<not found>')"
      399      runtime_print_kv "impdp" "$(oracle_core_get_binary impdp || echo '<not found>')"
>>>   400      runtime_print_kv "srvctl" "$(oracle_core_get_binary srvctl || echo '<not found>')"
      401      echo "==================================================="
      402  }
      403  
      404  # oracle_env_print_config_vars - Print Oracle configuration variables
```

**Decisão**: 

### 316 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_env.sh:455` · **Effort**: 4min

> Define a constant instead of using the literal 'ORACLE_HOME' 4 times.

```bash
      451      local new_home="$1"
      452      
      453      rt_assert_nonempty "ORACLE_HOME" "${new_home}"
      454      rt_assert_abs_path "ORACLE_HOME" "${new_home}"
>>>   455      rt_assert_dir_exists "ORACLE_HOME" "${new_home}"
      456      
      457      oracle_core_set_env "ORACLE_HOME=${new_home}"
      458      log "Using ORACLE_HOME: ${new_home}"
      459  }
```

**Decisão**: 

### 317 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_instance.sh:512` · **Effort**: 5min

> Remove the unused local variable 'sid'.

```bash
      508  # oracle_instance_get_thread - Get thread number for current SID (RAC)
      509  # Usage: thread=$(oracle_instance_get_thread [sid])
      510  # Returns: Thread number (usually same as instance number) or 1 for single instance
      511  oracle_instance_get_thread() {
>>>   512      local sid="${1:-${ORACLE_SID:-}}"
      513      
      514      # Check if RAC
      515      if oracle_cluster_is_rac; then
      516          # Query from database
```

**Decisão**: 

### 318 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_rman.sh:409` · **Effort**: 5min

> Remove the unused local variable 'tf_cnt'.

```bash
      405      rm -f "${sql_script}"
      406  
      407      if [[ ${exit_code} -eq 0 ]]; then
      408          # Count discovered items
>>>   409          local df_cnt tf_cnt rl_cnt
      410          df_cnt=$(grep -c "^[0-9]" "${output}" 2>/dev/null | grep -v "^--" | head -1) || df_cnt=0
      411          report_track_item "ok" "Discovery Map" "Generated in ${duration}s"
      412          report_track_metric "rman_discovery_duration" "${duration}" "set"
      413          report_track_step_done 0 "Discovery map generated: ${output}"
```

**Decisão**: 

### 319 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_rman.sh:409` · **Effort**: 5min

> Remove the unused local variable 'rl_cnt'.

```bash
      405      rm -f "${sql_script}"
      406  
      407      if [[ ${exit_code} -eq 0 ]]; then
      408          # Count discovered items
>>>   409          local df_cnt tf_cnt rl_cnt
      410          df_cnt=$(grep -c "^[0-9]" "${output}" 2>/dev/null | grep -v "^--" | head -1) || df_cnt=0
      411          report_track_item "ok" "Discovery Map" "Generated in ${duration}s"
      412          report_track_metric "rman_discovery_duration" "${duration}" "set"
      413          report_track_step_done 0 "Discovery map generated: ${output}"
```

**Decisão**: 

### 320 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/oracle_rman.sh:586` · **Effort**: 5min

> Remove the unused local variable 'window_err'.

```bash
      582      echo
      583      echo "================================================================"
      584      echo "  RESTORE WINDOW (Limites de Point-in-Time Recovery)"
      585      echo "================================================================"
>>>   586      local window_data window_err=""
      587      # Capture both stdout and stderr, log errors for debugging
      588      if ! window_data=$(oracle_rman_get_restore_window 2>&1); then
      589          log_debug "Restore window query failed: ${window_data:-unknown error}"
      590          window_data=""
```

**Decisão**: 

### 321 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_rman.sh:627` · **Effort**: 4min

> Define a constant instead of using the literal '----------------------------------------------------------------' 4 times.

```bash
      623      else
      624          report_kv "Archive Window" "(no archived logs cataloged)"
      625          echo "----------------------------------------------------------------"
      626          echo "  AVISO: Sem archived logs catalogados, PITR não disponível"
>>>   627          echo "----------------------------------------------------------------"
      628      fi
      629      echo "================================================================"
      630  }
      631  
```

**Decisão**: 

### 322 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_rman.sh:629` · **Effort**: 4min

> Define a constant instead of using the literal '================================================================' 9 times.

```bash
      625          echo "----------------------------------------------------------------"
      626          echo "  AVISO: Sem archived logs catalogados, PITR não disponível"
      627          echo "----------------------------------------------------------------"
      628      fi
>>>   629      echo "================================================================"
      630  }
      631  
      632  # oracle_rman_validate_pitr - Validate UNTIL_TIME/UNTIL_SCN against restore window
      633  # Returns: 0 if valid, 1 if invalid
```

**Decisão**: 

### 323 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `lib/oracle_rman.sh:767` · **Effort**: 4min

> Define a constant instead of using the literal '─────────────────────────────────────────────────────────────' 6 times.

```bash
      763          sed -n "1,50p" "${file}" | cat -n
      764      else
      765          echo "  (file does not exist)"
      766      fi
>>>   767      echo "─────────────────────────────────────────────────────────────"
      768  }
      769  
      770  #===============================================================================
      771  # SECTION 7: Reports & Window
```

**Decisão**: 

### 324 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `lib/runtime.sh:150` · **Effort**: 5min

> Remove the unused local variable 'name'.

```bash
      146  
      147  # rt_assert_regex - Assert value matches regex pattern
      148  # Usage: rt_assert_regex "EMAIL" "${EMAIL}" '^[a-z]+@[a-z]+\.[a-z]+$'
      149  rt_assert_regex() {
>>>   150      local name="$1" val="$2" pattern="$3"
      151      [[ "${val}" =~ ${pattern} ]] || die "${1} invalido: '${val}' (pattern: ${pattern})"
      152  }
      153  
      154  #===============================================================================
```

**Decisão**: 

### 325 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `migrate_v2.sh:700` · **Effort**: 4min

> Define a constant instead of using the literal 'status' 4 times.

```bash
      696  #===============================================================================
      697  
      698  mig_cleanup_on_exit() {
      699      warn "Interrupted"
>>>   700      report_metric "status" "INTERRUPTED"
      701      report_finalize 2>/dev/null || true
      702      local parfiles_dir="${PARFILES_DIR:-${SCRIPT_DIR}/../parfiles}"
      703      dp_cleanup_temp_parfiles "$parfiles_dir" 2>/dev/null || true
      704      exit 130
```

**Decisão**: 

### 326 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `restore.sh:1005` · **Effort**: 4min

> Define a constant instead of using the literal 'catalog' 4 times.

```bash
     1001          log_info "SKIP_TO=${skip_to}: BKPFULL=${BKPFULL}"
     1002      fi
     1003  
     1004      # Phase B: Bootstrap & Metadata (spfile, controlfile, pfile, mount)
>>>  1005      if [[ "${skip_to}" != "catalog" && "${skip_to}" != "restore" && "${skip_to}" != "recover" ]]; then
     1006          phase_bootstrap_and_metadata
     1007      else
     1008          # For skip mode, need to initialize transformation from mounted DB
     1009          log_info "SKIP_TO=${skip_to}: Skipping Phase B (Bootstrap & Metadata)"
```

**Decisão**: 

### 327 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `restore.sh:1023` · **Effort**: 4min

> Define a constant instead of using the literal 'recover' 4 times.

```bash
     1019      fi
     1020  
     1021      # Phase C: Catalog & Preview (analyze restore window, show commands)
     1022      # Catalog persists in controlfile. Skip mode assumes catalog was done previously.
>>>  1023      if [[ "${skip_to}" != "restore" && "${skip_to}" != "recover" ]]; then
     1024          phase_catalog_and_preview
     1025      else
     1026          log_info "SKIP_TO=${skip_to}: Skipping Phase C (Catalog & Preview) - assuming catalog already done"
     1027          report_phase "Catalog & Preview (Skip Mode)"
```

**Decisão**: 

### 328 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `restore.sh:1023` · **Effort**: 4min

> Define a constant instead of using the literal 'restore' 6 times.

```bash
     1019      fi
     1020  
     1021      # Phase C: Catalog & Preview (analyze restore window, show commands)
     1022      # Catalog persists in controlfile. Skip mode assumes catalog was done previously.
>>>  1023      if [[ "${skip_to}" != "restore" && "${skip_to}" != "recover" ]]; then
     1024          phase_catalog_and_preview
     1025      else
     1026          log_info "SKIP_TO=${skip_to}: Skipping Phase C (Catalog & Preview) - assuming catalog already done"
     1027          report_phase "Catalog & Preview (Skip Mode)"
```

**Decisão**: 

### 329 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `restore.sh:1077` · **Effort**: 4min

> Define a constant instead of using the literal '================================================================' 9 times.

```bash
     1073      echo "    1. Verify all tablespaces are ONLINE"
     1074      echo "    2. Run: rman target / <<< 'crosscheck backup; delete noprompt obsolete;'"
     1075      echo "    3. Take a fresh level 0 backup"
     1076      echo "    4. Test application connectivity"
>>>  1077      echo "================================================================"
     1078      echo ""
     1079  }
     1080  
     1081  # Parse command line arguments first
```

**Decisão**: 

### 330 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/run_all_tests.sh:655` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 42 times.

```bash
      651  
      652  echo
      653  echo "========================================"
      654  echo "  FINAL SUMMARY"
>>>   655  echo "========================================"
      656  echo
      657  echo "Total Passed: ${TOTAL_PASS}"
      658  echo "Total Failed: ${TOTAL_FAIL}"
      659  
```

**Decisão**: 

### 331 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_config_hierarchical.sh:134` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 4 times.

```bash
      130  
      131  echo
      132  echo "========================================"
      133  echo "  SUMMARY"
>>>   134  echo "========================================"
      135  echo
      136  echo "Total Tests: ${TEST_COUNT}"
      137  echo "Passed: ${PASS_COUNT}"
      138  echo "Failed: ${FAIL_COUNT}"
```

**Decisão**: 

### 332 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_config_profiles.sh:129` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 4 times.

```bash
      125  
      126  echo
      127  echo "========================================"
      128  echo "  SUMMARY"
>>>   129  echo "========================================"
      130  echo
      131  echo "Total Tests: ${TEST_COUNT}"
      132  echo "Passed: ${PASS_COUNT}"
      133  echo "Failed: ${FAIL_COUNT}"
```

**Decisão**: 

### 333 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_config_validation.sh:177` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 4 times.

```bash
      173  
      174  echo
      175  echo "========================================"
      176  echo "  SUMMARY"
>>>   177  echo "========================================"
      178  echo
      179  echo "Total Tests: ${TEST_COUNT}"
      180  echo "Passed: ${PASS_COUNT}"
      181  echo "Failed: ${FAIL_COUNT}"
```

**Decisão**: 

### 334 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_core.sh:412` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 22 times.

```bash
      408  
      409  echo
      410  echo "========================================"
      411  echo "  TEST SUMMARY"
>>>   412  echo "========================================"
      413  echo
      414  echo "Total Tests: ${TEST_COUNT}"
      415  echo "Passed: ${PASS_COUNT}"
      416  echo "Failed: ${FAIL_COUNT}"
```

**Decisão**: 

### 335 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_fixtures.sh:128` · **Effort**: 4min

> Define a constant instead of using the literal '' 5 times.

```bash
      124      file_path=$(echo "${line}" | cut -d"|" -f2)
      125      [[ "${file_path}" == /* ]]
      126  '
      127  
>>>   128  run_test "v_datafile can parse size in bytes" bash -c '
      129      line=$(head -1 "'"${FIXTURES_DIR}"'/v_datafile.txt")
      130      size=$(echo "${line}" | cut -d"|" -f4)
      131      [[ "${size}" =~ ^[0-9]+$ ]]
      132  '
```

**Decisão**: 

### 336 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_fixtures.sh:290` · **Effort**: 4min

> Define a constant instead of using the literal '' 7 times.

```bash
      286          status=$(report_dp_get_status "'"${FIXTURES_DIR}"'/datapump_success.txt")
      287          [[ "${status}" == "SUCCESS" ]]
      288      '
      289  
>>>   290      run_test "report_dp_get_status returns WITH_ERRORS" bash -c '
      291          source "'"${SCRIPT_DIR}"'/../lib/report.sh"
      292          status=$(report_dp_get_status "'"${FIXTURES_DIR}"'/datapump_with_errors.txt")
      293          [[ "${status}" == "WITH_ERRORS" ]]
      294      '
```

**Decisão**: 

### 337 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_fixtures.sh:323` · **Effort**: 4min

> Define a constant instead of using the literal '/discovery_map.txt\" | wc -l)' 5 times.

```bash
      319      [[ "${count}" -ge 1 ]]
      320  '
      321  
      322  run_test "count REDO entries" bash -c '
>>>   323      count=$(awk "/^--REDO--/{f=1;next} /^--/{f=0} f&&/\|/{print}" "'"${FIXTURES_DIR}"'/discovery_map.txt" | wc -l)
      324      [[ "${count}" -ge 1 ]]
      325  '
      326  
      327  #===============================================================================
```

**Decisão**: 

### 338 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_integration.sh:157` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 4 times.

```bash
      153  
      154  echo
      155  echo "========================================"
      156  echo "  SUMMARY"
>>>   157  echo "========================================"
      158  echo
      159  echo "Total Tests: ${TEST_COUNT}"
      160  echo "Passed: ${PASS_COUNT}"
      161  echo "Failed: ${FAIL_COUNT}"
```

**Decisão**: 

### 339 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_keyring.sh:272` · **Effort**: 4min

> Define a constant instead of using the literal 'mysecretpassword' 4 times.

```bash
      268  
      269      local retrieved
      270      retrieved=$(keyring_env_get "TEST" "password")
      271  
>>>   272      [[ "${retrieved}" == "mysecretpassword" ]]
      273  }
      274  
      275  run_test "password is decrypted when retrieved" test_password_decrypted_on_get
      276  
```

**Decisão**: 

### 340 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_keyring.sh:286` · **Effort**: 4min

> Define a constant instead of using the literal 'testpassword123' 8 times.

```bash
      282  echo "=== Testing Export Functionality ==="
      283  
      284  test_keyring_env_export_sets_vars() {
      285      _KEYRING_OPEN=1
>>>   286      _KEYRING_MASTER_KEY=$(echo -n "testpassword123" | openssl dgst -sha256 -binary | base64)
      287      _KEYRING_DATA='{"version":"1.0","salt":"abc123","environments":{}}'
      288  
      289      keyring_env_set "TEST" "user" "exportuser"
      290      keyring_env_set "TEST" "tns" "exporttns"
```

**Decisão**: 

### 341 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_keyring.sh:287` · **Effort**: 4min

> Define a constant instead of using the literal '{\"version\":\"1.0\",\"salt\":\"abc123\",\"environments\":{}}' 4 times.

```bash
      283  
      284  test_keyring_env_export_sets_vars() {
      285      _KEYRING_OPEN=1
      286      _KEYRING_MASTER_KEY=$(echo -n "testpassword123" | openssl dgst -sha256 -binary | base64)
>>>   287      _KEYRING_DATA='{"version":"1.0","salt":"abc123","environments":{}}'
      288  
      289      keyring_env_set "TEST" "user" "exportuser"
      290      keyring_env_set "TEST" "tns" "exporttns"
      291      keyring_env_set "TEST" "password" "exportpass"
```

**Decisão**: 

### 342 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_keyring.sh:291` · **Effort**: 4min

> Define a constant instead of using the literal 'password' 4 times.

```bash
      287      _KEYRING_DATA='{"version":"1.0","salt":"abc123","environments":{}}'
      288  
      289      keyring_env_set "TEST" "user" "exportuser"
      290      keyring_env_set "TEST" "tns" "exporttns"
>>>   291      keyring_env_set "TEST" "password" "exportpass"
      292  
      293      # Clear any existing vars
      294      unset DB_ADMIN_USER DB_ADMIN_PASSWORD DB_CONNECTION_STRING
      295  
```

**Decisão**: 

### 343 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_logging.sh:421` · **Effort**: 4min

> Define a constant instead of using the literal '' 49 times.

```bash
      417      source "'"${SCRIPT_DIR}"'/../lib/logging.sh"
      418      log_error "test" 2>&1 | grep -q "ERROR"
      419  '
      420  
>>>   421  run_test "warn works" bash -c '
      422      source "'"${SCRIPT_DIR}"'/../lib/logging.sh"
      423      warn "test" 2>&1 | grep -q "WARN"
      424  '
      425  
```

**Decisão**: 

### 344 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_logging_context.sh:102` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 4 times.

```bash
       98  
       99  echo
      100  echo "========================================"
      101  echo "  SUMMARY"
>>>   102  echo "========================================"
      103  echo
      104  echo "Total Tests: ${TEST_COUNT}"
      105  echo "Passed: ${PASS_COUNT}"
      106  echo "Failed: ${FAIL_COUNT}"
```

**Decisão**: 

### 345 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_module_dependencies.sh:223` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 4 times.

```bash
      219  echo
      220  echo
      221  echo "========================================"
      222  echo "  SUMMARY"
>>>   223  echo "========================================"
      224  echo
      225  echo "Total Tests: ${TEST_COUNT}"
      226  echo "Passed: ${PASS_COUNT}"
      227  echo "Failed: ${FAIL_COUNT}"
```

**Decisão**: 

### 346 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_oracle.sh:461` · **Effort**: 4min

> Define a constant instead of using the literal '' 18 times.

```bash
      457      result=$(_rman_clean_name "/u01/oradata/users01.dbf" "dbf")
      458      [[ "${result}" == "users01.dbf" ]]
      459  '
      460  
>>>   461  run_test "_rman_clean_name handles weird characters" bash -c '
      462      source "'"${SCRIPT_DIR}"'/../lib/oracle.sh"
      463      source "'"${SCRIPT_DIR}"'/../lib/oracle_rman.sh"
      464      result=$(_rman_clean_name "/u01/oradata/bad-name#file.dbf" "dbf")
      465      [[ "${result}" == "badnamefile.dbf" ]]
```

**Decisão**: 

### 347 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_oracle.sh:462` · **Effort**: 4min

> Define a constant instead of using the literal '/../lib/oracle.sh\"' 12 times.

```bash
      458      [[ "${result}" == "users01.dbf" ]]
      459  '
      460  
      461  run_test "_rman_clean_name handles weird characters" bash -c '
>>>   462      source "'"${SCRIPT_DIR}"'/../lib/oracle.sh"
      463      source "'"${SCRIPT_DIR}"'/../lib/oracle_rman.sh"
      464      result=$(_rman_clean_name "/u01/oradata/bad-name#file.dbf" "dbf")
      465      [[ "${result}" == "badnamefile.dbf" ]]
      466  '
```

**Decisão**: 

### 348 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_report.sh:361` · **Effort**: 4min

> Define a constant instead of using the literal '' 26 times.

```bash
      357      [[ "${status}" == "SUCCESS" ]]
      358      rm -f "${TMPFILE}"
      359  '
      360  
>>>   361  run_test "report_dp_get_status returns WITH_ERRORS" bash -c '
      362      source "'"${SCRIPT_DIR}"'/../lib/report.sh"
      363      TMPFILE=$(mktemp)
      364      echo "Job completed with error at 12:00" > "${TMPFILE}"
      365      status=$(report_dp_get_status "${TMPFILE}")
```

**Decisão**: 

### 349 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_report.sh:470` · **Effort**: 4min

> Define a constant instead of using the literal '' 16 times.

```bash
      466          count=$(report_count_pattern "'"${FIXTURES_DIR}"'/v_datafile.txt" "\.dbf")
      467          [[ "${count}" -ge 3 ]]
      468      '
      469  
>>>   470      run_test "fixture: parse_delimited on v_datafile sizes" bash -c '
      471          source "'"${SCRIPT_DIR}"'/../lib/report.sh"
      472          size=$(report_parse_delimited "'"${FIXTURES_DIR}"'/v_datafile.txt" "|" 4 | head -1)
      473          [[ "${size}" =~ ^[0-9]+$ ]]
      474      '
```

**Decisão**: 

### 350 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `tests/test_report_integration.sh:75` · **Effort**: 5min

> Remove the unused local variable 'report_file'.

```bash
       71          report_track_item "ok" "test" "ok" >/dev/null 2>&1
       72          report_track_step_done 0 "ok" >/dev/null 2>&1
       73      } >/dev/null 2>&1
       74  
>>>    75      local report_file="${_R_OUTPUT_DIR}/dp_test_report.md"
       76      # Don't finalize - just check tracking works
       77      [[ ${_R_STEP_COUNT} -gt 0 ]] || { (( fail_count++ )) || true; return 1; }
       78      [[ -n "${_R_METRICS[dp_rows_imported]:-}" ]] || { (( fail_count++ )) || true; return 1; }
       79  
```

**Decisão**: 

### 351 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `tests/test_report_integration.sh:154` · **Effort**: 5min

> Remove the unused local variable 'sess'.

```bash
      150      local test_name="Cross-module correlation by session"
      151  
      152      {
      153          report_init "Multi Test" "${TEST_LOGS}/multi" "multi_session" >/dev/null 2>&1
>>>   154          local sess="${_R_SESSION}"
      155  
      156          report_track_step "DP" >/dev/null 2>&1
      157          report_track_metric "dp_rows" "100" >/dev/null 2>&1
      158          report_track_step_done 0 "ok" >/dev/null 2>&1
```

**Decisão**: 

### 352 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_report_integration.sh:349` · **Effort**: 4min

> Define a constant instead of using the literal '==================================================' 5 times.

```bash
      345  echo "=================================================="
      346  echo "Total Tests: ${test_count}"
      347  echo "Passed: ${pass_count}"
      348  echo "Failed: ${fail_count}"
>>>   349  echo "=================================================="
      350  
      351  if [[ ${fail_count} -eq 0 ]]; then
      352      echo "✅ All integration tests passed!"
      353      exit 0
```

**Decisão**: 

### 353 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_restore.sh:481` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 14 times.

```bash
      477  
      478  echo
      479  echo "========================================"
      480  echo "  TEST SUMMARY"
>>>   481  echo "========================================"
      482  echo "Passed: ${PASS}"
      483  echo "Failed: ${FAIL}"
      484  echo
      485  
```

**Decisão**: 

### 354 · ⚪ MINOR · CODE_SMELL · `shelldre:S1481`
**Local**: `tests/test_rman_integration.sh:128` · **Effort**: 5min

> Remove the unused local variable 'cmdfile'.

```bash
      124  #===============================================================================
      125  
      126  # Mock oracle_rman_exec_verbose to simulate successful execution
      127  mock_oracle_rman_exec_verbose() {
>>>   128      local cmdfile="${1}" logfile="${2}" desc="${3:-}"
      129      # Create empty log file to simulate execution
      130      echo "Mock RMAN execution: ${desc}" > "${logfile}"
      131      return 0
      132  }
```

**Decisão**: 

### 355 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_rman_integration.sh:489` · **Effort**: 4min

> Define a constant instead of using the literal 'PREVIEW' 5 times.

```bash
      485      loaded_value=$(_rman_state_get "SESSION1_KEY")
      486  
      487      assert_eq "session1_value" "${loaded_value}" "Session 2: Value persisted across sessions"
      488  
>>>   489      if _rman_state_step_completed "PREVIEW"; then
      490          echo -e "${GREEN}[PASS]${NC} Session 2: Step completion persisted"
      491          PASS=$((PASS + 1))
      492      else
      493          echo -e "${RED}[FAIL]${NC} Session 2: Step completion should persist"
```

**Decisão**: 

### 356 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_rman_integration.sh:527` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 4 times.

```bash
      523      # Summary
      524      echo ""
      525      echo "========================================"
      526      echo "  TEST SUMMARY"
>>>   527      echo "========================================"
      528      echo "Passed: ${PASS}"
      529      echo "Failed: ${FAIL}"
      530  
      531      if [[ ${FAIL} -gt 0 ]]; then
```

**Decisão**: 

### 357 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_rman_state.sh:132` · **Effort**: 4min

> Define a constant instead of using the literal 'TEST_KEY' 4 times.

```bash
      128      assert_eq "test_value" "${result}" "Set and get simple value"
      129  
      130      # Update existing value
      131      _rman_state_set "TEST_KEY" "updated_value"
>>>   132      result=$(_rman_state_get "TEST_KEY")
      133      assert_eq "updated_value" "${result}" "Update existing value"
      134  
      135      # Get non-existent key with default
      136      result=$(_rman_state_get "NONEXISTENT_KEY" "default_val")
```

**Decisão**: 

### 358 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_rman_state.sh:381` · **Effort**: 4min

> Define a constant instead of using the literal '========================================' 4 times.

```bash
      377      # Summary
      378      echo ""
      379      echo "========================================"
      380      echo "  TEST SUMMARY"
>>>   381      echo "========================================"
      382      echo "Passed: ${PASS}"
      383      echo "Failed: ${FAIL}"
      384  
      385      if [[ ${FAIL} -gt 0 ]]; then
```

**Decisão**: 

### 359 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_runtime.sh:131` · **Effort**: 4min

> Define a constant instead of using the literal 'append' 4 times.

```bash
      127  echo "=== Testing rt_assert_enum ==="
      128  
      129  run_test "enum accepts valid value" rt_assert_enum "MODE" "read" "read" "write" "append"
      130  run_test "enum accepts any valid" rt_assert_enum "MODE" "append" "read" "write" "append"
>>>   131  run_test_expect_fail "enum rejects invalid" rt_assert_enum "MODE" "delete" "read" "write" "append"
      132  
      133  #===============================================================================
      134  # TEST: Validators - rt_assert_bool01
      135  #===============================================================================
```

**Decisão**: 

### 360 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_runtime.sh:252` · **Effort**: 4min

> Define a constant instead of using the literal '/../lib/config.sh\"' 4 times.

```bash
      248      [[ "${KEY3}" == "single quoted" ]]
      249  '
      250  
      251  run_test "load_config handles numbers" bash -c '
>>>   252      source "'"${SCRIPT_DIR}"'/../lib/config.sh"
      253      config_load "'"${TEMP_CONFIG}"'"
      254      [[ "${NUMBER}" == "42" ]]
      255  '
      256  
```

**Decisão**: 

### 361 · ⚪ MINOR · CODE_SMELL · `shelldre:S1192`
**Local**: `tests/test_runtime.sh:405` · **Effort**: 4min

> Define a constant instead of using the literal '' 28 times.

```bash
      401      source "'"${SCRIPT_DIR}"'/../lib/runtime.sh"
      402      [[ "$(runtime_format_duration 3665)" == "1h 1m 5s" ]]
      403  '
      404  
>>>   405  run_test "elapsed_since calculates time" bash -c '
      406      source "'"${SCRIPT_DIR}"'/../lib/runtime.sh"
      407      start=$(date +%s)
      408      sleep 1
      409      elapsed=$(runtime_elapsed_since ${start})
```

**Decisão**: 


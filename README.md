
# Backup Cittati

> Scripts para baixar viagens/detecções da API Cittati, gerar backups locais e compactar os dados após 10 dias consecutivos.

## 📦 Conteúdo do repositório

- `Backup_Cittati.py` – Backup flexível por data única ou intervalo, com filtros de empresa e linha e compactação automática quando existir sequência de 10 dias.
- `Diario.py` – Rotina diária (usa o dia anterior por padrão) com renovação automática de token e compactação de lotes.
- `Compactador.py` – Reprocessa a pasta `backups_cittati/` e gera arquivos `.zip` de 10 em 10 dias.
- `backups_cittati/` – Saída padrão dos backups em `.txt` (JSON).
- `logs/` – Registros de execução do script diário.
- `.env.example` – Template dos segredos necessários.

## ✅ Pré-requisitos

- Python 3.10 ou superior instalado.
- Acesso à internet para chamar os endpoints da Cittati.
- Usuário e senha válidos fornecidos pela Cittati.

## 🚀 Como preparar o ambiente (Windows, macOS ou Linux)

```bash
git clone https://github.com/seu-usuario/Backup_Cittati.git
cd Backup_Cittati

python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt

copy .env.example .env  # Windows
# cp .env.example .env  # macOS / Linux
```

Abra o arquivo `.env` criado e preencha com o **usuário** e a **senha** informados pela Cittati. Esses valores são carregados automaticamente pelos scripts via [`python-dotenv`](https://github.com/theskumar/python-dotenv).

## 🔐 Variáveis de ambiente

| Nome              | Descrição                              | Exemplo            |
|-------------------|----------------------------------------|--------------------|
| `CITTATI_USUARIO` | Usuário de autenticação na API Cittati | `sintram.ws`       |
| `CITTATI_SENHA`   | Senha correspondente                   | `MinhaSenhaSecreta`|

Sem `.env`, os scripts continuam aceitando variáveis de ambiente já carregadas no sistema.

## 🧪 Como executar

### 1. Backup customizado (`Backup_Cittati.py`)

Processar um único dia com todas as empresas e linhas (omita o sufixo no nome do arquivo quando for "todas"):

```powershell
python Backup_Cittati.py --data 20251125 --empresa todas --linha todas
```

Processar intervalo de datas para uma empresa/linha específicos:

```powershell
python Backup_Cittati.py --inicio-fim 20251120 20251123 --empresa empresa@cittati.com --linha 301C
```

Argumentos disponíveis:

- `--data YYYYMMDD` – Executa apenas no dia informado.
- `--inicio-fim YYYYMMDD YYYYMMDD` – Executa de forma inclusiva entre as datas.
- `--empresa` – E-mail retornado no login. Use `todas` para consultar todas as que seu usuário possui acesso.
- `--linha` – Código da linha. Use `todas` para trazer todas.

> **Nota:** Depois de salvar cada dia, o script executa automaticamente a mesma rotina de compactação usada no `Diario.py`. Assim que houver 10 arquivos consecutivos em `backups_cittati/`, um `.zip` é gerado e os arquivos individuais daquele bloco são removidos.

### 2. Rotina diária (`Diario.py`)

Consulta o dia anterior automaticamente. Também aceita uma data opcional em qualquer formato comum (`YYYYMMDD`, `DD/MM/YYYY`, `YYYY-MM-DD`).

```powershell
python Diario.py 20251125
```

### 3. Compactação em lotes (`Compactador.py`)

Cria `.zip` para cada sequência de 10 dias consecutivos em `backups_cittati/` e remove os arquivos individuais.

```powershell
python Compactador.py
```

## 📂 Saída e logs

- `backups_cittati/backup_cittati_<data>[_opcionais].txt` – Dados retornados pela API em JSON.
- `backups_cittati/backups_cittati_lote_<inicio>_<fim>.zip` – Resultado da compactação.
- `logs/backup_status.log` – Status de cada execução do script `Diario.py` (`INICIADO`, `CONCLUIDO`, `ERRO`).

## 🛠️ Troubleshooting

- **Token expirado** – Os scripts renovam o token automaticamente após a cada 5 empresas. Se o erro persistir, verifique credenciais e conectividade.
- **Erro 429/500** – Há estratégia de retry com backoff. Caso a API siga indisponível, aguarde alguns minutos.
- **Sem dados (HTTP 204)** – O arquivo é salvo vazio (`[]`) para a empresa/linha correspondente.

Ficou com dúvidas? Abra uma issue ou ajuste o script conforme sua necessidade – o projeto é simples e pensado para ser adaptado rapidamente.

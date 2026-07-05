# Classificação de Células Sanguíneas — Guia de Instalação

Projeto Final M3 · Processamento de Imagens · UNIVALI

Este guia explica, passo a passo, como rodar o notebook
`classificacao_celulas_sanguineas.ipynb` em qualquer máquina (Windows, Linux ou
macOS), **com ou sem placa de vídeo NVIDIA**.

> Onde os comandos diferem entre sistemas, há uma nota indicando. A base é Windows.

---

## 1. Pré-requisitos (instalar uma vez)

1. **Python 3.11 ou 3.12** (64-bit) — baixe em https://www.python.org/downloads/
   Na instalação (Windows), marque a caixa **"Add Python to PATH"**.
   > Evite o Python 3.13 por enquanto, para não ter problema com alguma biblioteca.

2. **VSCode** — https://code.visualstudio.com/

3. **(Opcional, só quem tem GPU NVIDIA)** Driver NVIDIA atualizado.
   Baixe pelo site da NVIDIA ou pelo GeForce Experience.
   **Não** é preciso instalar o CUDA Toolkit completo — o PyTorch já traz o
   necessário. Só o driver precisa estar em dia.

---

## 2. Obter os arquivos do projeto

Coloque estes arquivos em uma pasta, por exemplo `trabalho_m3/`:

- `classificacao_celulas_sanguineas.ipynb`
- `README.md`
- `requirements.txt`
- `.gitignore`

Se estiver usando Git:
```bash
git clone <URL_DO_REPOSITORIO>
cd trabalho_m3
```

---

## 3. Baixar o dataset e organizar as pastas

O dataset **não** vai no repositório (é grande). Baixe do Kaggle:

**https://www.kaggle.com/datasets/paultimothymooney/bloodcells**

Descompacte e coloque dentro de uma pasta `data/` ao lado do notebook. A estrutura
final deve ficar assim:

```
trabalho_m3/
├── classificacao_celulas_sanguineas.ipynb
├── requirements.txt
├── README.md
└── data/
    └── dataset2-master/
        └── dataset2-master/
            └── images/
                ├── TRAIN/   (EOSINOPHIL, LYMPHOCYTE, MONOCYTE, NEUTROPHIL)
                ├── TEST/    (as mesmas 4 classes)
                └── TEST_SIMPLE/
```

> Não precisa acertar o nível exato de aninhamento — o notebook procura
> automaticamente a pasta que contém `TRAIN` e `TEST` dentro de `data/`.
> Dica: para a dupla, é mais rápido compartilhar a pasta `data/` já pronta
> (Google Drive, pen drive) do que cada um baixar do Kaggle.

---

## 4. Abrir o projeto no VSCode

1. Abra o VSCode → **File → Open Folder** → selecione a pasta `trabalho_m3/`.
2. Instale as extensões (ícone de extensões na barra lateral):
   - **Python** (Microsoft)
   - **Jupyter** (Microsoft)
3. Abra um terminal: **Terminal → New Terminal**.

---

## 5. Criar o ambiente virtual (.venv)

No terminal, dentro da pasta do projeto:

```bash
python -m venv .venv
```

Ativar o ambiente:

- **Windows (PowerShell):**
  ```powershell
  .venv\Scripts\activate
  ```
  Se der erro de permissão, rode antes:
  ```powershell
  Set-ExecutionPolicy -Scope Process RemoteSigned
  ```
- **Linux / macOS:**
  ```bash
  source .venv/bin/activate
  ```

Quando ativo, aparece `(.venv)` no início da linha do terminal.

---

## 6. Instalar as dependências

### Passo 6.1 — Instalar o PyTorch (escolha UMA opção)

**Opção A — Máquina COM GPU NVIDIA:**
Primeiro descubra sua versão de CUDA rodando `nvidia-smi` e olhando o número em
"CUDA Version" no canto superior direito.

```bash
# Driver com CUDA 12.6 ou superior (mais comum em placas recentes):
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu126
```
> Se o `nvidia-smi` mostrar CUDA 11.x, troque `cu126` por `cu118`.
> ⚠️ **Não use `cu121`** — esse índice foi descontinuado e dá erro
> "No matching distribution found".

**Opção B — Máquina SEM GPU (só CPU):**
```bash
pip install torch torchvision
```
> Funciona igual, mas o treino fica bem mais lento. Serve para testar/apresentar.

### Passo 6.2 — Instalar o restante das bibliotecas

```bash
pip install -r requirements.txt
```

---

## 7. Selecionar o kernel no notebook

1. Abra `classificacao_celulas_sanguineas.ipynb`.
2. No canto superior direito, clique em **Select Kernel**.
3. Escolha o Python do ambiente `.venv` que você criou.
4. Se pedir para instalar o `ipykernel`, aceite.

---

## 8. Verificar se a GPU foi reconhecida

Rode a **primeira célula de código** (a dos imports). Ela imprime o dispositivo:

- `Dispositivo: cuda` + "NVIDIA GeForce RTX ..." → GPU OK ✅
- `Dispositivo: cpu` → rodará na CPU (ok se a máquina não tem GPU; se tem,
  veja a Solução de Problemas abaixo).

Ou teste direto no terminal:
```bash
python -c "import torch; print('CUDA:', torch.cuda.is_available())"
```

---

## 9. Rodar o notebook

Clique em **Run All** (ou rode as células em ordem, de cima para baixo).

- Na **primeira execução**, o notebook baixa os pesos pré-treinados da ResNet18
  (~45 MB) — precisa de internet nesse momento.
- Tempo de treino: **~20–25 min numa GPU** como a RTX 4050; **bem mais na CPU**.
- No final, abre a interface **Gradio** para testar com qualquer imagem
  (é onde o professor pode subir uma imagem na apresentação).

> A célula de instalação (célula 2) está **comentada de propósito** — o "Run All"
> não vai reinstalar nada, já que você instalou tudo no Passo 6.

---

## 10. Solução de problemas

**`ERROR: No matching distribution found for torch`**
Você usou o índice `cu121` (descontinuado). Use `cu126` (ou `cu118` para drivers
antigos). Veja o Passo 6.1.

**`torch.cuda.is_available()` retorna `False` numa máquina com GPU**
Quase sempre é um destes:
1. Instalou o PyTorch de CPU (sem o `--index-url`). Desinstale e reinstale:
   ```bash
   pip uninstall torch torchvision
   pip install torch torchvision --index-url https://download.pytorch.org/whl/cu126
   ```
2. Driver NVIDIA desatualizado — atualize e reinicie.

**O notebook trava/congela ao carregar as imagens (Windows)**
É o `num_workers`. O notebook já usa `0` no Windows automaticamente. Se você mudou,
volte para `0`.

**`CUDA out of memory`**
Reduza o `BATCH_SIZE` na célula correspondente de `32` para `16` (ou `8`).

**`ModuleNotFoundError` (cv2, seaborn, gradio, etc.)**
O ambiente `.venv` não está ativo ou as dependências não foram instaladas.
Reative o `.venv` (Passo 5) e rode `pip install -r requirements.txt`.

**Kernel errado / bibliotecas "somem"**
Confirme que o kernel selecionado no canto superior direito é o do `.venv`
(Passo 7), e não um Python global do sistema.

---

## Estrutura final esperada

```
trabalho_m3/
├── .venv/                          (ambiente virtual — não vai pro Git)
├── data/                           (dataset — não vai pro Git)
├── modelo/                         (gerado ao rodar; pesos .pth)
├── classificacao_celulas_sanguineas.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

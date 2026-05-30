# Proyecto Walter — README

Este repositorio contiene notebooks y scripts para entrenamiento y simulación de tráfico de red.

**Resumen:**
- `entrenamiento.ipynb`: Notebook principal para análisis y procesamiento de datos.
- `servidorSimulado.ipynb`: Notebook/script que simula tráfico de red enviando registros por socket.

**Entorno Python (recomendado)**
- **Tipo:** `venv` (ubicado en `.venv` dentro del workspace).
- **Crear venv:**

```powershell
python -m venv .venv
```

- **Activar (PowerShell):**

```powershell
.\.venv\Scripts\Activate.ps1
```

- **Activar (CMD):**

```cmd
.\.venv\Scripts\activate.bat
```

**Instalar dependencias**
- Desde la venv activa:

```powershell
pip install -r requirements.txt
```

- Instalación puntual (ejemplo `pyarrow`):

```powershell
pip install pyarrow
```

**Notas sobre `kagglehub` / `kagglesdk`**
- Si ves errores con `kagglehub` importando `kagglesdk.get_web_endpoint`, la versión conocida compatible en este workspace es `kagglehub==0.3.13` con `kagglesdk==0.1.27`.
- Para forzar estas versiones:

```powershell
pip install "kagglehub==0.3.13" "kagglesdk==0.1.27"
```

**Ejecutar los notebooks**
- Abre [entrenamiento.ipynb](entrenamiento.ipynb) o [servidorSimulado.ipynb](servidorSimulado.ipynb) en VS Code y selecciona el kernel que apunte al Python de la venv (`.venv\Scripts\python.exe`).
- Desde la terminal, puedes comprobar el ejecutable activo con:

```powershell
python -c "import sys; print(sys.executable)"
```

**Ejecutar `servidorSimulado` como script**
- Convierte el notebook a script y ejecútalo (útil para producción):

```powershell
jupyter nbconvert --to script servidorSimulado.ipynb --output servidorSimulado.py
python servidorSimulado.py
```

- Asegúrate de que el dataset existe en la ruta esperada (ejemplo usado en el notebook):
.cache/kagglehub/datasets/dhoogla/unswnb15/versions/<n>

**Datos (Kaggle)**
- Puedes descargar el dataset desde el notebook usando `kagglehub` o manualmente con las utilidades de Kaggle. Revisa que la variable `dataset_dir` en [servidorSimulado.ipynb](servidorSimulado.ipynb) apunte a la carpeta con los archivos `.parquet`.

**CUDA / GPU (opcional)**
- Si quieres usar GPU, instala la versión de la librería que necesites según tu GPU y versión de CUDA. Ejemplos:

- PyTorch (usa el selector oficial en https://pytorch.org/get-started/locally/):

```powershell
# Ejemplo: instalar PyTorch con CUDA 12.1 (ajusta según tu sistema)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
```

- TensorFlow GPU: sigue las instrucciones oficiales en https://www.tensorflow.org/install

**Problemas comunes**
- Si un import falla dentro del notebook, confirma que el kernel apunta al Python de `.venv` y que las librerías están instaladas allí.
- Para reinstalar dependencias limpias:

```powershell
pip install --upgrade pip
pip install -r requirements.txt --force-reinstall
```

**Archivos relevantes**
- Notebook principal: [entrenamiento.ipynb](entrenamiento.ipynb)
- Servidor de simulación: [servidorSimulado.ipynb](servidorSimulado.ipynb)
- Entorno (virtualenv): [.venv](.venv)
- Dependencias: [requirements.txt](requirements.txt)

Si quieres, puedo también:
- Generar un script de arranque para crear/activar la venv y lanzar los notebooks.
- Añadir instrucciones detalladas para instalar PyTorch/TensorFlow según tu GPU.

---
Fecha: 2026-05-29
# RepoWalterBasura

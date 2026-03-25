  "scripts": {
    "build": "esbuild src/index.ts --bundle --platform=node --outfile=dist/index.js --format=esm --external:@modelcontextprotocol/sdk --external:zod",
    "typecheck": "tsc --noEmit --skipLibCheck",
    "dev": "ts-node-esm src/index.ts",
    "start": "node dist/index.js",
    "test": "jest",
    "test:unit": "jest tests/unit",
    "test:integration": "npm run build && bruno-cli run examples/",
    "lint": "eslint src/ --ext .ts",
    "format": "prettier --write src/",
    "clean": "rm -rf dist",
    "prepare": "npm run build"
  },# Configuración de Variables de Sistema Windows para Node.js

## ⚙️ VARIABLE NODE_OPTIONS (PERMANENTE)

### Opción 1: PowerShell Admin (Recomendado)

```powershell
# Ejecutar PowerShell como Administrator
[Environment]::SetEnvironmentVariable("NODE_OPTIONS", "--max-old-space-size=4096", "User")

# Verificar que se guardó:
[Environment]::GetEnvironmentVariable("NODE_OPTIONS", "User")

# Para aplicarlo inmediatamente en la sesión actual:
$env:NODE_OPTIONS = "--max-old-space-size=4096"
```

### Opción 2: CMD (Admin)

```batch
# Ejecutar CMD como Administrator
setx NODE_OPTIONS "--max-old-space-size=4096"

# Verificar:
echo %NODE_OPTIONS%
```

### Opción 3: UI Gráfica (paso a paso)

1. **Presionar `Win + X`** → Seleccionar **"Sistema"**
2. Ir a **"Configuración avanzada del sistema"** (búsqueda)
3. Click en **"Variables de entorno"**
4. Click en **"Nueva..."** bajo "Variables de usuario"
   - Nombre: `NODE_OPTIONS`
   - Valor: `--max-old-space-size=4096`
5. Click **OK** → **OK** → **Aplicar**
6. **Cerrar y abrir terminal nueva** para que tome efecto

---

## 📊 VALORES RECOMENDADOS

**Por disponibilidad de RAM:**

| RAM Sistema | NODE_OPTIONS | Uso |
|-------------|--------------|-----|
| 4GB | `--max-old-space-size=1024` | Mínimo |
| 8GB | `--max-old-space-size=2048` | Estándar |
| 16GB | `--max-old-space-size=4096` | Recomendado |
| 32GB+ | `--max-old-space-size=8192` | Build TypeScript |

---

## 🚀 CONFIGURACIÓN COMPLETA PARA bruno-mcp

### 1. Variable de Ambiente Global (duradero)

```powershell
# PowerShell Admin
[Environment]::SetEnvironmentVariable("NODE_OPTIONS", "--max-old-space-size=4096", "User")
```

### 2. Variables Adicionales Opcionales

```powershell
# Habilitar garbage collection explícito
[Environment]::SetEnvironmentVariable("NODE_EXPOSE_GC", "true", "User")

# Debug avanzado (opcional)
[Environment]::SetEnvironmentVariable("NODE_DEBUG", "stream", "User")
```

### 3. Script de Inicialización (Alternativa)

Crear archivo `startup.bat`:

```batch
@echo off
set NODE_OPTIONS=--max-old-space-size=4096
set NODE_EXPOSE_GC=true
cd "C:\Users\Jotapp\Documents\Codigo\Bruno API\bruno-mcp"
npm start
```

---

## ✅ VERIFICACIÓN

Después de aplicar la variable, verificar que se reconoce:

```powershell
# Ver variable de usuario:
$env:NODE_OPTIONS

# Debería mostrar: --max-old-space-size=4096

# En Node.js:
node -e "console.log(process.env.NODE_OPTIONS)"
```

---

## 🔄 RESET (Si algo sale mal)

```powershell
# Eliminar variable de usuario:
[Environment]::SetEnvironmentVariable("NODE_OPTIONS", "", "User")

# O manualmente:
# Win + X → Sistema → Variables de entorno → Buscar NODE_OPTIONS → Eliminar
```

---

## 💡 TIPS ADICIONALES

### Monitorear Memoria en Tiempo Real

```powershell
# En una ventana separada mientras corre el servidor:
while ($true) {
    $proc = Get-Process node -ErrorAction SilentlyContinue
    if ($proc) {
        $mem = ($proc.WorkingSet / 1MB)
        Write-Host "Node Memory: $([Math]::Round($mem))MB - $(Get-Date)"
        Start-Sleep -Seconds 5
    } else {
        Write-Host "No hay proceso node corriendo"
        Start-Sleep -Seconds 2
    }
}
```

### Build con Memoria Explícita (Sin Variable Global)

```batch
REM Temporal para solo este comando:
set NODE_OPTIONS=--max-old-space-size=8192
npm run build
```

### Habilitar Garbage Collection Agresivo

Para reducción máxima de memoria (sacrifica velocidad):

```powershell
[Environment]::SetEnvironmentVariable("NODE_OPTIONS", "--max-old-space-size=4096 --expose-gc", "User")
```

Luego en código:

```javascript
// Cada 30 segundos
setInterval(() => {
    if (global.gc) {
        global.gc();
        console.log('GC executed');
    }
}, 30000);
```

---

## 🎯 RESUMEN RÁPIDO

**Para usuario Jotapp, máquina con 16GB de RAM:**

```powershell
# Ejecutar 1 vez (PowerShell Admin):
[Environment]::SetEnvironmentVariable("NODE_OPTIONS", "--max-old-space-size=4096 --expose-gc", "User")

# Cerrar terminal y abrir nueva - LISTO!
# Ya no necesita setear nada más para bruno-mcp
```

---

## ❓ FAQ

**P: ¿Qué pasa si establecer valor muy alto?**
R: Utilizará más RAM innecesariamente, puede hacer más lento el GC. Usar el valor recomendado para tu RAM.

**P: ¿Necesito hacerlo para dev y producción?**
R: Solo para el build de TypeScript (dev). Para runtime, aplicar con `node --expose-gc`.

**P: ¿Por qué 4096 y no más?**
R: Node.js limita automáticamente a 50% de RAM del sistema. En 16GB = máx ~8GB. 4096 es buen balance.


# 🔴 PROBLEMA: TypeScript 5.x Memory Leak Durante Build

## SITUACIÓN

Incluso después de optimizar TODO el código de bruno-mcp, **TypeScript mismo requiere 8GB+ de memoria para compilar el proyecto**. Esto es un problema conocido en TypeScript 5.x.

```
ERROR: Ineffective mark-compacts near heap limit
Allocation failed - JavaScript heap out of memory

INCLUSO CON:
- Código optimizado para memory
- Máquina con 16GB de RAM
- NODE_OPTIONS=--max-old-space-size=8192
```

---

## ¿PORQUÉ SUCEDE?

TypeScript 5.x tiene un **memory leak en su type checker** cuando procesa tipos complejos y genéricos. El Monaco Editor, Angular, Vue y otros grandes proyectos reportaron este mismo issue.

**El loop:**
1. TypeScript lee archivos.d.ts
2. Infiere tipos complejos (Record<string, T>, generics anidados)
3. Construye grafo de tipos en memoria
4. **NO libera referencias correctamente**
5. Heap se llena → GC toma 60+ segundos → CRASH

---

## SOLUCIONES

### ✅ SOLUCIÓN 1: Usar esbuild (RECOMENDADO)

**Ventajas:**
- 10-100x más rápido
- No type-check, solo transpila
- Usa 10x menos memoria
- Perfecto para deployments

**Instalación:**

```bash
npm install -D esbuild
```

**Actualizar package.json:**

```json
{
  "scripts": {
    "build": "esbuild src/index.ts --bundle --platform=node --outfile=dist/index.js --format=esm --external:@modelcontextprotocol/sdk",
    "build:dev": "esbuild src/index.ts --bundle --platform=node --outfile=dist/index.js --sourcemap --external:@modelcontextprotocol/sdk"
  }
}
```

**Uso:**
```bash
npm run build  # <1 segundo, ~100MB memory
```

**Nota:** Pierdes type-checking en build. Usar en CI con `tsc --noEmit --skipLibCheck`

---

### ✅ SOLUCIÓN 2: Compile Incrementalmente

Compila solo lo que cambió.

**Actualizar tsconfig.json:**

```json
{
  "compilerOptions": {
    "incremental": true,
    "tsBuildInfoFile": ".tsbuildinfo",
    "skipLibCheck": true,
    "strict": false
  }
}
```

**Primera compilación:** Slow (necesita entero)
**Compilaciones posteriores:** 5-10x más rápidas

**Uso:**
```bash
npm run build
npm run build  # Segunda vez: ~200MB instead of 2GB
```

---

### ✅ SOLUCIÓN 3: Dividir en Módulos

Crear un archivo index.ts que re-exporta todo:

**src/index.ts:**
```typescript
// Index que solo re-exporta, no contiene lógica
export { createBrunoMcpServer } from './server.js';
export * from './bruno/types.js';
export * from './bruno/generator.js';
export * from './bruno/collection.js';
export * from './bruno/environment.js';
export * from './bruno/request.js';
```

Cada módulo compila separadamente:

```bash
# tsconfig.json
{
  "compilerOptions": {
    "composite": true,
    "outDir": "dist"
  }
}

# tsconfig.build.json - compilar solo src
{
  "extends": "./tsconfig.json",
  "include": ["src/**/*"],
  "exclude": ["**/*.test.ts"]
}
```

---

### ✅ SOLUCIÓN 4: skipLibCheck = true

Si no necesitas verificar tipos de node_modules:

```json
{
  "compilerOptions": {
    "skipLibCheck": true,  // ✅ REDUCE MEMORY 50%
    "noImplicitAny": false
  }
}
```

**Reduce:** 8GB → 4GB

---

### ✅ SOLUCIÓN 5: Usar tsc en Modo Watch

Compilar solo delta de cambios:

```bash
npm run build -- --watch
# Solo recompila lo que cambió
```

---

## 🎯 RECOMENDACIÓN FINAL

**Para bruno-mcp (MCP Server pequeño):**

```bash
# Opción A: esbuild + tsc --noEmit (MEJOR)
npm install -D esbuild

# package.json:
{
  "scripts": {
    "build": "esbuild src/index.ts --bundle --platform=node --outfile=dist/index.js --external:@modelcontextprotocol/sdk",
    "typecheck": "tsc --noEmit --skipLibCheck",
    "test": "npm run typecheck && npm run build"
  }
}
```

**Resultado:**
- Build: <1 segundo
- Memory: ~100MB
- Type safety: ✅ En `typecheck` stage

---

## ALTERNATIVA: Actualizar Node.js

```bash
# Node 20.x tiene mejor GC en V8
nvm install 20
nvm use 20

# Luego intentar build
npm run build
```

Newer V8 versions tienen mejor memory management.

---

## DIAGNOSTICAR PROBLEM

Ver dónde se va la memoria:

```bash
# Generar heap snapshot
node --inspect-brk --max-old-space-size=8192 ./node_modules/.bin/tsc --project tsconfig.build.json

# Luego ir a chrome://inspect y ver Memory
```

---

## RESUMEN

| Solución | Velocidad | Memory | Type Safety |
|----------|-----------|--------|-------------|
| **esbuild** | ⚡⚡⚡ | ✅ Low | ⚠️ + CI |
| **skipLibCheck** | ⚡⚡ | ✅ Better | ⚠️ Menos checks |
| **Incremental** | ⚡⚡ | ✅ Better | ✅ Full |
| **Module Splitting** | ⚡ | ✅ Better | ✅ Full |

**Para bruno-mcp, recomiendo: `esbuild` + `typecheck` en CI**


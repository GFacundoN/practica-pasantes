# Repositorio de Practica — Pasantes

Bienvenido/a al repositorio de practica del equipo.  
Este repo existe para que aprendas el flujo de trabajo real con Git y GitHub antes de sumarte a proyectos de produccion.

---

## Instrucciones de la practica

Segui el PDF instructivo que te entrego el responsable del equipo.  
El flujo basico que vas a practicar es:

```
[Clonar repo] -> [Moverse a dev] -> [Crear tu rama] -> [Hacer cambios]
-> [Commitear] -> [Pushear] -> [Abrir Pull Request] -> [Esperar revision]
```

---

## Estructura de ramas

| Rama | Proposito |
|------|-----------|
| `main` | Produccion — estable, no se toca directamente |
| `dev`  | Integracion — de aca salen y llegan todas las ramas de practica |
| `feature/practica-tunombre` | Tu rama personal de practica |

---

## Estructura del repositorio

```
practica-pasantes/
├── README.md          <- este archivo
└── pasantes/          <- carpeta donde cada uno agrega su archivo
    └── tunombre.md    <- el archivo que vas a crear vos
```

---

## Machete de comandos Git

### Setup inicial

```bash
# Configurar identidad (solo la primera vez)
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"

# Clonar el repositorio
git clone https://github.com/GFacundoN/practica-pasantes.git
cd practica-pasantes
```

---

### Ver estado e informacion

```bash
git status                     # ver archivos modificados / sin trackear
git branch                     # ver ramas locales
git branch -a                  # ver ramas locales Y remotas
git log --oneline              # historial de commits (compacto)
git log --oneline --graph      # historial con grafico de ramas
git diff                       # ver que cambio pero aun no esta en staging
```

---

### Trabajar con ramas

```bash
# Traer rama remota al local
git checkout -b dev origin/dev

# Crear y moverse a una nueva rama
git checkout -b feature/practica-tunombre

# Cambiar de rama
git checkout dev
git checkout feature/practica-tunombre

# Ver en que rama estas
git branch
```

---

### Ciclo de trabajo diario

```bash
# 1. Verificar estado
git status

# 2a. Agregar un archivo especifico al staging
git add pasantes/tunombre.md

# 2b. Agregar todos los archivos modificados
git add .

# 3. Hacer el commit
git commit -m "feat: descripcion del cambio"

# 4. Subir al remoto (primera vez)
git push --set-upstream origin feature/practica-tunombre

# 4. Subir al remoto (veces siguientes)
git push
```

---

### Mantener tu rama actualizada

```bash
# Traer cambios de dev al local
git checkout dev
git pull origin dev

# Volver a tu rama e incorporar los cambios de dev
git checkout feature/practica-tunombre
git merge dev
```

---

### Traer cambios del remoto

```bash
# Trae y muestra los cambios sin aplicarlos
git fetch

# Trae y aplica los cambios directamente
git pull

# Traer una rama remota especifica
git pull origin dev
```

---

### Guardar cambios temporalmente (sin commitear)

```bash
# Guardar cambios sin commitear
git stash

# Recuperar los cambios guardados
git stash pop

# Ver lista de stashes
git stash list
```

---

### Mensajes de commit — convencion

| Prefijo | Cuando usarlo |
|---------|---------------|
| `feat:` | Agregar algo nuevo |
| `fix:`  | Corregir un error |
| `docs:` | Cambios en documentacion |
| `style:`| Formato, espacios (sin cambio de logica) |
| `refactor:` | Reorganizar codigo sin cambiar comportamiento |

**Ejemplos:**
```
feat: agrego presentacion de Maria
fix: corrijo typo en el titulo
docs: actualizo seccion de tecnologias
```

---

## Flujo completo resumido

```bash
git clone https://github.com/GFacundoN/practica-pasantes.git
cd practica-pasantes
git checkout -b dev origin/dev
git pull origin dev
git checkout -b feature/practica-tunombre

# ... hace tus cambios ...

git status
git add pasantes/tunombre.md
git commit -m "feat: agrego presentacion de tunombre"
git push --set-upstream origin feature/practica-tunombre

# -> Ir a GitHub y abrir la Pull Request apuntando a dev
```

---

## Preguntas frecuentes

**A que rama apunto mi Pull Request?**  
Siempre a `dev`. Nunca directamente a `main`.

**Puedo commitear directamente en dev o main?**  
No. Siempre trabaja en tu propia rama y mergea via Pull Request.

**Que hago si me sale un conflicto?**  
Abri el archivo en conflicto, busca las marcas `<<<<<<<`, `=======` y `>>>>>>>`, decide que codigo conservar, guarda, hace `git add` y `git commit`.

**Cuantos commits debo hacer?**  
Al menos 3 en esta practica. En proyectos reales, cada commit debe representar un cambio pequeno, coherente y descriptivo.

---

*Repositorio de uso interno — Equipo de desarrollo*

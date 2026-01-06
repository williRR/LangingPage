# 24 Pasos a Tu Peso Ideal — Landing Page

Sitio web estático y optimizado para SEO de un curso online de nutrición y pérdida de peso.

## 📋 Estructura

```
.
├── index2.html                      # Página principal (landing)
├── pago-seguro.html                 # Redirect a pasarela de pagos
├── contacto.html                    # Página de contacto
├── descargo-de-responsabilidad.html # Descargo legal
├── politica-de-privacidad.html      # Política de privacidad
├── terminos-y-condiciones.html      # Términos y condiciones
├── css/                             # Estilos
├── js/                              # Scripts
├── images/                          # Imágenes optimizadas
├── netlify.toml                     # Configuración Netlify
├── vercel.json                      # Configuración Vercel
└── README.md                        # Este archivo
```

## 🚀 Deploy a Netlify

### Opción 1: Desde Git (Recomendado)

1. Sube tu repositorio a GitHub, GitLab o Bitbucket
2. Ve a [Netlify](https://netlify.com)
3. Haz clic en "New site from Git"
4. Selecciona tu repositorio
5. Netlify detectará automáticamente `netlify.toml`
6. ¡Listo! Tu sitio estará publicado

### Opción 2: Drag & Drop

1. Ve a [Netlify Drop](https://app.netlify.com/drop)
2. Arrastra la carpeta del proyecto
3. ¡Tu sitio será publicado al instante!

## 🌐 Deploy a Vercel

### Opción 1: Desde Git (Recomendado)

1. Sube tu repositorio a GitHub
2. Ve a [Vercel](https://vercel.com)
3. Importa tu proyecto desde Git
4. Vercel detectará automáticamente `vercel.json`
5. ¡Listo! Tu sitio estará publicado

### Opción 2: CLI

```bash
npm i -g vercel
vercel
```

Sigue las instrucciones interactivas.

## ⚙️ Configuración

### Variables de Entorno (Si fuera necesario)

Para agregar variables privadas sin exponerlas en el código:

**Netlify:**
- Ve a Site Settings → Build & Deploy → Environment

**Vercel:**
- Ve a Settings → Environment Variables

## 🔒 Headers de Seguridad

Ambas configuraciones incluyen:
- `X-Content-Type-Options: nosniff` - Previene MIME sniffing
- `X-Frame-Options: SAMEORIGIN` - Previene clickjacking
- `X-XSS-Protection` - Protección XSS
- `Referrer-Policy` - Control de referrer

## ⚡ Caché Optimizado

- **CSS y JS**: Cache de 1 año (archivos inmutables)
- **Imágenes**: Cache de 1 año
- **HTML**: Sin cache (para cambios rápidos)

## 📊 SEO

- ✅ Meta tags completos
- ✅ Schema JSON-LD (Course + Organization)
- ✅ Descripciones optimizadas
- ✅ Alt text en imágenes
- ✅ Sitemap.xml (opcional)

## 🛠️ Desarrollo Local

```bash
# Python 3
python -m http.server 8000

# Node.js
npx http-server

# O con Netlify Dev
npm install -g netlify-cli
netlify dev
```

Accede a `http://localhost:8000`

## 📝 Checklist pre-deploy

- [ ] Todos los links son correctos
- [ ] Imágenes están optimizadas
- [ ] Facebook Pixel ID reemplazado con el real
- [ ] Email de contacto verificado
- [ ] HTTPS habilitado (automático en Netlify/Vercel)
- [ ] Robots.txt revisado (opcional)

## 🎯 Monitorización post-deploy

**En Netlify:**
- Analytics
- Deploy logs
- Performance

**En Vercel:**
- Web Analytics
- Edge Network insights
- Performance metrics

## 📞 Soporte

Para problemas de deployment:
- [Docs Netlify](https://docs.netlify.com/)
- [Docs Vercel](https://vercel.com/docs)

---

**Creado:** Enero 2026  
**Autor:** FlorGuevara.com

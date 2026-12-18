# Mostrador

Caja y finanzas para un kiosco de barrio: las empleadas cobran (lector de códigos, fichas o buscador), sale el ticket (impreso o PDF por WhatsApp) y el dueño ve finanzas, cierres de caja, compras y stock.

**Demo:** https://mostrador-kiosco.vercel.app — PIN de Sofi `1111`, Caro `2222`, dueño `0000`.

**Repo:** https://github.com/operonhub/mostrador-kiosco

Es una **demo**: todo vive en el navegador (localStorage) con datos de ejemplo. La IA de fotos y el CAE de ARCA están simulados. El plan para la versión real está en [PLAN.md](PLAN.md).

## Cómo correrlo

Es un solo archivo, `index.html`, sin build ni dependencias de npm. Abrilo en el navegador o levantá un server estático:

```
npx serve .
```

## Deploy

Vercel (proyecto `mostrador-kiosco`) está conectado a este repo: **cada push a `main` se publica solo**.

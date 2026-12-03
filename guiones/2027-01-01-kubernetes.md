# Reel 13 · ¿Qué es Kubernetes? (hecho: r13, voz Marta · Inworld)

Fecha: vie 1 ene 2027 19:00 · Duración objetivo: 35-45 s · Tag: CLOUD · Sigue a R01/R02 (Docker) y R10/R11 (Cloud Run, serverless).

## Escena 1 · Hook
- **Título en pantalla:** ¿Y si tienes 100? 📦
- **Visual:** Un contenedor 🐳 que se multiplica hasta llenar la pantalla.
- **Voz:** "Ya sabes meter tu app en un contenedor con Docker. Pero, ¿y si tienes cien? Para eso está Kubernetes."

## Escena 2 · Metáfora
- **Título en pantalla:** El capitán del puerto ⚓
- **Visual:** Puerto con cajas (contenedores) y un capitán que las coloca en barcos (máquinas).
- **Voz:** "Si cada contenedor es una caja en un barco, Kubernetes es el capitán del puerto: decide dónde va cada una."

## Escena 3 · Tú pides, él cumple
- **Título en pantalla:** Quiero 3 copias.
- **Visual:** Tarjeta de código `replicas: 3` → tres cajas verdes.
- **Voz:** "Tú le dices lo que quieres, por ejemplo: tres copias de mi app. Y él se encarga de que siempre haya tres."

## Escena 4 · Se arregla solo
- **Título en pantalla:** Se cae → vuelve 🔁
- **Visual:** Una caja se pone roja ❌ y aparece otra verde ✅. Luego tráfico 📈 y aparecen más cajas.
- **Voz:** "Si una copia se cae, la vuelve a levantar solo. Y si llega mucho tráfico, puede añadir más copias."

## Escena 5 · Vocabulario
- **Título en pantalla:** Pod · Nodo · Clúster
- **Visual:** Cajas anidadas: Clúster ⊃ Nodos (máquinas) ⊃ Pods ⊃ 🐳 contenedor. Abajo: `kubectl get pods`.
- **Voz:** "Las piezas básicas: el pod, donde vive tu contenedor, y el nodo, la máquina donde corre. Todo junto es el clúster."

## Escena 6 · Cierre
- **Tarjetas:** 🐳 Docker = las cajas · ⚓ Kubernetes = el capitán · 🔁 Se cura solo · 📈 Escala
- **Voz:** "Docker crea las cajas, Kubernetes las organiza. Guárdalo y sígueme para más tec sin lío."

---
Notas técnicas: Kubernetes (K8s) orquesta contenedores. Estado deseado declarativo (Deployment con `replicas: 3`); el controlador recrea pods caídos. Escalado horizontal con HorizontalPodAutoscaler (si está configurado; por eso "puede añadir"). Pod = unidad mínima, uno o más contenedores; nodo = máquina (VM o física); clúster = nodos + plano de control. `kubectl get pods` lista los pods. Ejemplos gestionados: GKE, EKS, AKS.

Caption sugerido:
Docker hace las cajas. ¿Quién las organiza? ⚓

Kubernetes = el capitán del puerto:
📦 Le pides 3 copias y mantiene 3
🔁 Si una se cae, la levanta solo
📈 Si hay tráfico, añade más

💾 Guárdalo
💬 ¿Lo usas en el trabajo o te da miedo todavía?

#tecsinlio #programacion #aprendeaprogramar #ingenieriadesoftware #tecnologia #kubernetes #docker #devops #cloud

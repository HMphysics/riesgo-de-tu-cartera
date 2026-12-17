# ¿Tu cartera está repartida? · Riesgo de bolsa y bonos

Calculadora de la entrevista de **Patricia Malagón** a **Héctor Melchor Alaiz** (OMA Quant) en el canal de YouTube [Trabajatudinero](https://www.youtube.com/@Trabajatudinero_1).

Página: https://hmphysics.github.io/riesgo-de-tu-cartera/

## Qué hace

Eliges cuánto tienes en bolsa y cuánto en bonos y la página te dice:

- **De dónde viene de verdad el riesgo.** Una 60/40 en dinero es ≈ 90/10 en riesgo con los supuestos de la entrevista (bolsa 16 % al año, bonos 6 %, correlación 0,2).
- **Cuánto se mueve la cartera en un año normal y cuánto podría caer en un mal año** (1,65 veces el movimiento normal).
- **Cómo quedaría repartiendo por riesgo**: con dos activos, en proporción inversa a lo que se mueve cada uno, de modo que cada parte aporte la mitad del riesgo.

## Cómo funciona

Una sola página estática (`index.html`), sin dependencias ni servidor. Todo se calcula en el navegador.

- Varianza de la cartera: w²σ_b² (bolsa) + (1−w)²σ_r² (bonos) + 2w(1−w)ρσ_bσ_r.
- Aportación al riesgo de la bolsa: su término más la mitad del término compartido, dividido por la varianza total.
- Reparto por riesgo con dos activos: w_bolsa = σ_bonos / (σ_bolsa + σ_bonos), sea cual sea la correlación.

## Aviso

Contenido educativo. No es asesoramiento de inversión ni una recomendación de comprar o vender. Las volatilidades y la correlación son supuestos de ejemplo, no previsiones. Las rentabilidades pasadas no garantizan resultados futuros.

© 2026 OMA by Marot · [omaquant.com](https://www.omaquant.com)

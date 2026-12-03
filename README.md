# ACM Systems: Demand Forecasting and Operations Platform

*[Versión en español](README.es.md)*

Seminar project by Alejandro Carvajal and Mateo Chang, Universidad del Norte. It grew out of work with a real company; **everything in this repository uses synthetic data** and a fictional company, *Distribuidora Ejemplo S.A.S.*

![Python](https://img.shields.io/badge/Python%203.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django%205.2-092E20?style=flat-square&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

![ACM Systems landing page with a 3D model of the six operating areas](docs/capturas/acm3d-01-portada-escritorio.jpg)

## What it does

A web platform for a distributor that manages inventory by lot and expiration date. It brings requests, inventory, purchasing, receiving, sales, receivables, and bank reconciliation into one system.

- **Demand forecasting and replenishment.** Forecasts weekly demand for each product and suggests when and how much to order.
- **Traceability.** Follows each product from the internal request to the sale and the payment.
- **Rule-based agents with human approval.** Nine agents watch for situations such as low stock, expiring lots, or overdue invoices and propose an action. A person approves or discards it, and the platform re-checks the data before executing.
- **3D presentation.** An interactive walkthrough of the six operating areas.

The interface is in Spanish.

## How the forecast is chosen

For each product, several candidates compete on the same weekly series: historical average, last value, moving averages, exponential smoothing, Croston-SBA for intermittent demand, same week last year, and a global ridge regression trained on all products.

- The weeks are split in time order: training, a selection window of up to 26 weeks, and a final test of the last 8 weeks.
- Each forecast only uses earlier weeks. The method with the lowest mean absolute error in the selection window is kept; the test window is reported but never used to choose.
- Weeks that ended out of stock are excluded, because sales in those weeks do not show real demand.
- On ties, the simpler method wins.

**Results on the synthetic scenario (30 products):** choosing a method per product cut test error by 18.6% compared with using the historical average for all of them. The trained ridge model was chosen for only 2 of 30 products, so the platform uses simpler methods when the model is not clearly better.

<table>
  <tr>
    <td width="50%"><img src="docs/capturas/06-pronostico-escritorio.png" alt="Forecast screen for one product"></td>
    <td width="50%"><img src="docs/capturas/08-propuesta-agente-escritorio.png" alt="Purchase proposal from the replenishment agent"></td>
  </tr>
  <tr>
    <td><sub>Forecast for one product: weekly history, next 4 weeks with an 80% interval, and the comparison of candidate methods.</sub></td>
    <td><sub>A replenishment agent's purchase proposal, waiting for a person to approve it.</sub></td>
  </tr>
</table>

Full method, metrics, and limits: [docs/MODELOS.md](docs/MODELOS.md) (Spanish).

## Run it locally (Windows)

Requires Windows 10 or 11 and Python 3.13. From the repository folder, in PowerShell:

```powershell
.\INSTALAR.ps1
.\INICIAR_FERIA.ps1
```

Then open http://127.0.0.1:8790/. The installer creates the environment, the local database, and the synthetic scenario, which takes a few minutes. See [README.es.md](README.es.md) for reset options and demo accounts.

## Tests

```powershell
.venv\Scripts\python.exe manage.py verificar_escenario
.venv\Scripts\python.exe manage.py test
```

`verificar_escenario` checks that inventory, payables, receivables, and bank balances match their documents. The test suite had 266 automated tests when the documentation was written. No test connects to the internet.

## Documentation (Spanish)

| Document | Contents |
|---|---|
| [docs/MODELOS.md](docs/MODELOS.md) | Forecasting, payment matching, and collections: method, evaluation, and measured results |
| [docs/AGENTES.md](docs/AGENTES.md) | What each agent does and who approves it |
| [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md) | Apps, data flow, configuration, and security |
| [docs/DATOS_SINTETICOS.md](docs/DATOS_SINTETICOS.md) | How the synthetic scenario is generated |
| [docs/SUPUESTOS_Y_LIMITES.md](docs/SUPUESTOS_Y_LIMITES.md) | Assumptions and limits |
| [docs/capturas/](docs/capturas/) | Screenshots |

## Limits

The results come from a synthetic scenario. They show that the method works as designed, not that it improves a real company's operations.

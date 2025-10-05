
# 🧵 Monitoramento de Enfesto – MVP Sprint 4 (Hermes Reply)

Este repositório consolida as Sprints 1–3 em um **MVP integrado** fim-a-fim:
**Sensores (simulados) → Ingestão → Banco Relacional → ML → Dashboard/Alertas**.

## ▶️ Como rodar (ordem)
1. **Coleta/Ingestão**
   ```bash
   python ingest/sim_collect.py
   python ingest/load_to_db.py
   ```
2. **ML**
   ```bash
   python ml/train_model.py
   ```
3. **Dashboard (opcional)**
   ```bash
   streamlit run dashboard/app.py
   ```

## 🎥 Vídeo da Sprint-4
Demonstração do fluxo ponta-a-ponta: sensores simulados → ingestão → banco → ML → dashboard/alerta.  

👉 [Assista ao vídeo no YouTube](https://youtu.be/Sdqpn-quPPc)

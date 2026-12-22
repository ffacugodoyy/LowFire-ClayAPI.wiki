rules:
  LFEconomyPlus->LFLuckyCoin:
    - READ
    - ACTION
  LFLuckyCoin->LFEconomyPlus:
    - READ
    - WRITE_STATE
  LFEconomyPlus->LFEventManager:
    - READ
    - ACTION
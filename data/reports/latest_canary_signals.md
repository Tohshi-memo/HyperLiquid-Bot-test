# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T03:07:30.897437+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.11` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0015` n `13`; crypto_alt avg `-0.0526` n `240`; crypto_major avg `-0.179` n `8`; equity avg `-0.0423` n `198`; fx avg `-0.0008` n `6`; index avg `0.0001` n `27`; metal avg `-0.0044` n `21`; unknown avg `-0.1416` n `1352`
- 1h: commodity avg `-0.0003` n `13`; crypto_alt avg `-0.2269` n `240`; crypto_major avg `-0.8061` n `8`; equity avg `-0.1193` n `198`; fx avg `0.0065` n `6`; index avg `0.0017` n `27`; metal avg `-0.0196` n `21`; unknown avg `5.4249` n `1350`
- 4h: commodity avg `-0.0655` n `13`; crypto_alt avg `0.2333` n `240`; crypto_major avg `-1.1074` n `8`; equity avg `-0.1409` n `198`; fx avg `0.0126` n `6`; index avg `0.0026` n `27`; metal avg `-0.0466` n `21`; unknown avg `127.6401` n `1286`
- 24h: commodity avg `0.0775` n `13`; crypto_alt avg `0.3696` n `240`; crypto_major avg `-0.3859` n `8`; equity avg `-0.3026` n `198`; fx avg `0.0207` n `6`; index avg `-0.0407` n `27`; metal avg `0.0521` n `21`; unknown avg `158.1157` n `1070`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal

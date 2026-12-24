# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T09:07:44.126679+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0264` n `13`; crypto_alt avg `0.0745` n `240`; crypto_major avg `0.0105` n `8`; equity avg `-0.0564` n `198`; fx avg `-0.0028` n `6`; index avg `-0.0146` n `27`; metal avg `0.0165` n `21`; unknown avg `1.8388` n `1346`
- 1h: commodity avg `-0.0473` n `13`; crypto_alt avg `0.2814` n `240`; crypto_major avg `0.1907` n `8`; equity avg `0.0971` n `198`; fx avg `-0.0433` n `6`; index avg `-0.0205` n `27`; metal avg `0.0159` n `21`; unknown avg `256.3755` n `1348`
- 4h: commodity avg `-0.1832` n `13`; crypto_alt avg `1.6425` n `240`; crypto_major avg `1.436` n `8`; equity avg `0.4871` n `198`; fx avg `-0.0018` n `6`; index avg `-0.0007` n `27`; metal avg `0.1693` n `21`; unknown avg `14.6009` n `1266`
- 24h: commodity avg `-0.5222` n `13`; crypto_alt avg `1.8839` n `240`; crypto_major avg `2.1455` n `8`; equity avg `1.9237` n `197`; fx avg `-0.0828` n `6`; index avg `0.0805` n `27`; metal avg `0.7098` n `21`; unknown avg `26.2124` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1365`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1009`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal

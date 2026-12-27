# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T06:07:34.017633+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0008` n `13`; crypto_alt avg `0.01` n `240`; crypto_major avg `0.0284` n `8`; equity avg `0.0299` n `206`; fx avg `-0.0013` n `6`; index avg `0.0051` n `27`; metal avg `0.0023` n `21`; unknown avg `1.9528` n `1335`
- 1h: commodity avg `0.0108` n `13`; crypto_alt avg `0.1638` n `240`; crypto_major avg `0.0031` n `8`; equity avg `0.0046` n `206`; fx avg `0.024` n `6`; index avg `0.0029` n `27`; metal avg `0.0083` n `21`; unknown avg `2.003` n `1331`
- 4h: commodity avg `-0.0246` n `13`; crypto_alt avg `0.0233` n `240`; crypto_major avg `-0.1209` n `8`; equity avg `0.0224` n `206`; fx avg `0.0033` n `6`; index avg `-0.0007` n `27`; metal avg `0.0275` n `21`; unknown avg `137.5236` n `1197`
- 24h: commodity avg `-0.0928` n `13`; crypto_alt avg `-0.7312` n `240`; crypto_major avg `0.1742` n `8`; equity avg `0.4862` n `203`; fx avg `-0.0181` n `6`; index avg `-0.0024` n `27`; metal avg `0.0545` n `21`; unknown avg `160.1509` n `1019`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T11:52:33.304136+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0345` n `13`; crypto_alt avg `-0.0093` n `240`; crypto_major avg `0.0219` n `8`; equity avg `0.0619` n `170`; fx avg `0.0067` n `6`; index avg `0.012` n `27`; metal avg `-0.0244` n `21`; unknown avg `0.4245` n `1279`
- 1h: commodity avg `0.0615` n `13`; crypto_alt avg `-0.3112` n `240`; crypto_major avg `-0.0257` n `8`; equity avg `0.1962` n `170`; fx avg `-0.0393` n `6`; index avg `0.0159` n `27`; metal avg `-0.0148` n `21`; unknown avg `-0.1909` n `1263`
- 4h: commodity avg `-0.1024` n `13`; crypto_alt avg `-0.5712` n `240`; crypto_major avg `-0.0366` n `8`; equity avg `0.8241` n `170`; fx avg `0.0594` n `6`; index avg `0.084` n `27`; metal avg `-0.1442` n `21`; unknown avg `-0.1528` n `1191`
- 24h: commodity avg `-0.3609` n `13`; crypto_alt avg `0.1252` n `240`; crypto_major avg `-1.3754` n `8`; equity avg `1.088` n `170`; fx avg `-0.0259` n `6`; index avg `0.1853` n `27`; metal avg `-0.2459` n `21`; unknown avg `280.0705` n `1112`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1273`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal

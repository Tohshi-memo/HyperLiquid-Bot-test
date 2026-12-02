# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T06:52:27.864665+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0267` n `13`; crypto_alt avg `0.1038` n `240`; crypto_major avg `0.0755` n `8`; equity avg `0.0024` n `168`; fx avg `-0.006` n `6`; index avg `0.0328` n `27`; metal avg `0.0121` n `21`; unknown avg `7.9594` n `1267`
- 1h: commodity avg `0.0206` n `13`; crypto_alt avg `0.0563` n `240`; crypto_major avg `0.0741` n `8`; equity avg `0.1045` n `168`; fx avg `0.0311` n `6`; index avg `0.0304` n `27`; metal avg `0.1799` n `21`; unknown avg `9.2208` n `1238`
- 4h: commodity avg `0.1174` n `13`; crypto_alt avg `0.1721` n `240`; crypto_major avg `0.1788` n `8`; equity avg `-0.2866` n `168`; fx avg `0.0298` n `6`; index avg `-0.0612` n `27`; metal avg `0.3809` n `21`; unknown avg `6.5795` n `1224`
- 24h: commodity avg `1.0015` n `13`; crypto_alt avg `-0.8596` n `240`; crypto_major avg `-0.8056` n `8`; equity avg `0.8568` n `168`; fx avg `0.0124` n `6`; index avg `0.0981` n `27`; metal avg `-0.0082` n `21`; unknown avg `184.3308` n `1106`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0559`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0495`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0483`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0481`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0406`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0395`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0395`, n `668`, weak_sample_signal

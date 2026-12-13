# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T12:37:27.546925+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `76.33` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `0.114` n `240`; crypto_major avg `0.221` n `8`; equity avg `0.0553` n `169`; fx avg `0.0031` n `6`; index avg `0.0059` n `27`; metal avg `0.0126` n `21`; unknown avg `-0.0146` n `1278`
- 1h: commodity avg `-0.0007` n `13`; crypto_alt avg `-0.0727` n `240`; crypto_major avg `0.0146` n `8`; equity avg `0.1247` n `169`; fx avg `0.0231` n `6`; index avg `0.0062` n `27`; metal avg `0.0204` n `21`; unknown avg `0.0004` n `1228`
- 4h: commodity avg `0.0015` n `13`; crypto_alt avg `-0.4337` n `240`; crypto_major avg `-0.8897` n `8`; equity avg `-0.3511` n `169`; fx avg `0.0202` n `6`; index avg `-0.0217` n `27`; metal avg `0.007` n `21`; unknown avg `1.6109` n `1220`
- 24h: commodity avg `0.0698` n `13`; crypto_alt avg `0.6828` n `240`; crypto_major avg `0.4819` n `8`; equity avg `0.286` n `169`; fx avg `0.0323` n `6`; index avg `0.0271` n `27`; metal avg `0.0661` n `21`; unknown avg `88.6992` n `1107`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1756`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1528`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1497`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T18:22:25.343938+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.41` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0043` n `13`; crypto_alt avg `-0.5846` n `240`; crypto_major avg `-0.527` n `8`; equity avg `-0.051` n `169`; fx avg `0.0` n `6`; index avg `-0.0039` n `27`; metal avg `-0.0095` n `21`; unknown avg `6.0358` n `1267`
- 1h: commodity avg `0.0039` n `13`; crypto_alt avg `-0.1014` n `240`; crypto_major avg `0.5163` n `8`; equity avg `0.3979` n `169`; fx avg `-0.0008` n `6`; index avg `0.0317` n `27`; metal avg `-0.0124` n `21`; unknown avg `45.1174` n `1205`
- 4h: commodity avg `0.0229` n `13`; crypto_alt avg `1.059` n `240`; crypto_major avg `1.1059` n `8`; equity avg `0.4983` n `169`; fx avg `0.0293` n `6`; index avg `0.0543` n `27`; metal avg `0.0083` n `21`; unknown avg `42.6442` n `1187`
- 24h: commodity avg `-0.0876` n `13`; crypto_alt avg `-9.1316` n `240`; crypto_major avg `-9.1669` n `8`; equity avg `-1.0529` n `169`; fx avg `-0.0098` n `6`; index avg `-0.0676` n `27`; metal avg `0.0123` n `21`; unknown avg `48.5515` n `1025`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0578`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0574`, n `668`, weak_sample_signal

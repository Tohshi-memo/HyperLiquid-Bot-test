# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T03:37:26.966570+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.83` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0008` n `13`; crypto_alt avg `-0.0022` n `240`; crypto_major avg `-0.0934` n `8`; equity avg `-0.0164` n `212`; fx avg `-0.0029` n `6`; index avg `-0.0001` n `27`; metal avg `0.0035` n `21`; unknown avg `0.5496` n `1501`
- 1h: commodity avg `0.0102` n `13`; crypto_alt avg `0.141` n `240`; crypto_major avg `0.1413` n `8`; equity avg `0.0547` n `212`; fx avg `0.0108` n `6`; index avg `0.008` n `27`; metal avg `0.0002` n `21`; unknown avg `3.176` n `1481`
- 4h: commodity avg `-0.0921` n `13`; crypto_alt avg `0.4907` n `240`; crypto_major avg `0.2264` n `8`; equity avg `0.2123` n `212`; fx avg `0.0356` n `6`; index avg `0.0178` n `27`; metal avg `-0.039` n `21`; unknown avg `0.6491` n `1385`
- 24h: commodity avg `0.4234` n `13`; crypto_alt avg `-2.0383` n `240`; crypto_major avg `-2.1593` n `8`; equity avg `-1.3064` n `212`; fx avg `0.0118` n `6`; index avg `-0.1536` n `27`; metal avg `-0.0953` n `21`; unknown avg `0.3924` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1475`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1432`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1389`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1316`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1266`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T20:22:27.402255+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.03` n `13`; crypto_alt avg `-0.3766` n `240`; crypto_major avg `-0.3801` n `8`; equity avg `-0.037` n `212`; fx avg `0.0` n `6`; index avg `-0.0016` n `27`; metal avg `-0.0031` n `21`; unknown avg `3.1266` n `1503`
- 1h: commodity avg `0.0338` n `13`; crypto_alt avg `-0.2589` n `240`; crypto_major avg `-0.2796` n `8`; equity avg `-0.0212` n `212`; fx avg `0.0033` n `6`; index avg `-0.0012` n `27`; metal avg `-0.0269` n `21`; unknown avg `9.391` n `1463`
- 4h: commodity avg `0.3374` n `13`; crypto_alt avg `-0.6926` n `240`; crypto_major avg `-0.3857` n `8`; equity avg `-0.0915` n `212`; fx avg `0.0011` n `6`; index avg `0.0047` n `27`; metal avg `-0.0236` n `21`; unknown avg `18.6234` n `1413`
- 24h: commodity avg `0.2018` n `13`; crypto_alt avg `1.5084` n `240`; crypto_major avg `0.7778` n `8`; equity avg `-0.0762` n `212`; fx avg `0.0384` n `6`; index avg `0.006` n `27`; metal avg `-0.0988` n `21`; unknown avg `-0.0379` n `1052`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1416`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.141`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1245`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1209`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal

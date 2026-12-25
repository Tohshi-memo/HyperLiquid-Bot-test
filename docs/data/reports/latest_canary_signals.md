# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T05:37:32.529630+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `73.91` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0063` n `13`; crypto_alt avg `0.1816` n `240`; crypto_major avg `0.2515` n `8`; equity avg `-0.0054` n `198`; fx avg `0.0026` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0035` n `21`; unknown avg `77.9566` n `1370`
- 1h: commodity avg `0.0147` n `13`; crypto_alt avg `0.3195` n `240`; crypto_major avg `0.4783` n `8`; equity avg `-0.0079` n `198`; fx avg `0.0074` n `6`; index avg `-0.0042` n `27`; metal avg `0.0124` n `21`; unknown avg `9.6138` n `1346`
- 4h: commodity avg `-0.0631` n `13`; crypto_alt avg `0.4637` n `240`; crypto_major avg `0.489` n `8`; equity avg `-0.268` n `198`; fx avg `-0.0035` n `6`; index avg `-0.0189` n `27`; metal avg `0.0102` n `21`; unknown avg `7.7641` n `1334`
- 24h: commodity avg `-0.4974` n `13`; crypto_alt avg `2.3819` n `240`; crypto_major avg `2.5344` n `8`; equity avg `0.4784` n `198`; fx avg `0.0506` n `6`; index avg `-0.0263` n `27`; metal avg `0.002` n `21`; unknown avg `3.0004` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1357`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal

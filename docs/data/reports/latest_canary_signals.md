# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T05:07:29.866886+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `75.92` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0021` n `13`; crypto_alt avg `0.0988` n `239`; crypto_major avg `0.0323` n `8`; equity avg `0.0086` n `168`; fx avg `-0.0006` n `6`; index avg `0.0027` n `27`; metal avg `0.0037` n `20`; unknown avg `5.136` n `1250`
- 1h: commodity avg `-0.0089` n `13`; crypto_alt avg `0.1516` n `239`; crypto_major avg `0.0257` n `8`; equity avg `0.0195` n `168`; fx avg `-0.0064` n `6`; index avg `0.0047` n `27`; metal avg `0.0182` n `20`; unknown avg `6.7624` n `1252`
- 4h: commodity avg `0.006` n `13`; crypto_alt avg `0.0675` n `239`; crypto_major avg `0.044` n `8`; equity avg `0.4025` n `168`; fx avg `0.0053` n `6`; index avg `0.0452` n `27`; metal avg `0.032` n `20`; unknown avg `4.7863` n `1242`
- 24h: commodity avg `0.0922` n `13`; crypto_alt avg `-2.2166` n `239`; crypto_major avg `-0.9526` n `8`; equity avg `0.3615` n `168`; fx avg `-0.0075` n `6`; index avg `0.0339` n `27`; metal avg `0.0605` n `20`; unknown avg `3.2658` n `1053`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1508`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1381`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1339`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal

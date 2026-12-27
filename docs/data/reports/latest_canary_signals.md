# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T02:07:33.022758+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0094` n `13`; crypto_alt avg `0.0076` n `240`; crypto_major avg `0.0507` n `8`; equity avg `0.0332` n `206`; fx avg `-0.0044` n `6`; index avg `0.0` n `27`; metal avg `-0.0005` n `21`; unknown avg `-0.1987` n `1351`
- 1h: commodity avg `0.0115` n `13`; crypto_alt avg `0.2405` n `240`; crypto_major avg `0.1649` n `8`; equity avg `0.075` n `206`; fx avg `-0.0088` n `6`; index avg `0.0001` n `27`; metal avg `0.0013` n `21`; unknown avg `0.5191` n `1345`
- 4h: commodity avg `-0.0477` n `13`; crypto_alt avg `-0.2145` n `240`; crypto_major avg `-0.2043` n `8`; equity avg `0.1041` n `206`; fx avg `-0.0348` n `6`; index avg `0.0006` n `27`; metal avg `0.0013` n `21`; unknown avg `236.0908` n `1321`
- 24h: commodity avg `-0.0517` n `13`; crypto_alt avg `-1.471` n `240`; crypto_major avg `-1.1799` n `8`; equity avg `0.3629` n `203`; fx avg `-0.0208` n `6`; index avg `-0.0078` n `27`; metal avg `0.0006` n `21`; unknown avg `102.3969` n `1071`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal

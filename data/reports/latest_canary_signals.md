# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T21:07:28.545144+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0285` n `13`; crypto_alt avg `-0.5188` n `240`; crypto_major avg `-0.5038` n `8`; equity avg `-0.6709` n `168`; fx avg `-0.0125` n `6`; index avg `-0.0631` n `27`; metal avg `-0.0652` n `21`; unknown avg `1.0619` n `1205`
- 1h: commodity avg `-0.0047` n `13`; crypto_alt avg `-0.0626` n `240`; crypto_major avg `-0.4409` n `8`; equity avg `-0.7956` n `168`; fx avg `0.0007` n `6`; index avg `-0.0674` n `27`; metal avg `-0.0557` n `21`; unknown avg `1.6974` n `1205`
- 4h: commodity avg `0.1011` n `13`; crypto_alt avg `-0.6444` n `240`; crypto_major avg `-0.234` n `8`; equity avg `0.0114` n `168`; fx avg `-0.0164` n `6`; index avg `-0.0043` n `27`; metal avg `0.1204` n `21`; unknown avg `187.8463` n `1179`
- 24h: commodity avg `0.1566` n `13`; crypto_alt avg `-0.9753` n `240`; crypto_major avg `-1.1785` n `8`; equity avg `-0.4365` n `168`; fx avg `-0.0658` n `6`; index avg `-0.0681` n `27`; metal avg `0.7724` n `21`; unknown avg `157.1795` n `1070`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0583`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0542`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0542`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.051`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0496`, n `668`, weak_sample_signal

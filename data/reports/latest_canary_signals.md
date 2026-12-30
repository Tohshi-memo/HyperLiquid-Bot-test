# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T13:07:34.982098+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0372` n `13`; crypto_alt avg `0.0217` n `240`; crypto_major avg `-0.0501` n `8`; equity avg `-0.0314` n `206`; fx avg `-0.0282` n `6`; index avg `-0.0084` n `27`; metal avg `0.0792` n `21`; unknown avg `1.5497` n `1484`
- 1h: commodity avg `0.1062` n `13`; crypto_alt avg `0.0348` n `240`; crypto_major avg `-0.0846` n `8`; equity avg `0.1192` n `206`; fx avg `-0.0267` n `6`; index avg `0.013` n `27`; metal avg `-0.0097` n `21`; unknown avg `2.564` n `1484`
- 4h: commodity avg `0.0256` n `13`; crypto_alt avg `0.1765` n `240`; crypto_major avg `-0.0961` n `8`; equity avg `0.3216` n `206`; fx avg `-0.0099` n `6`; index avg `0.0518` n `27`; metal avg `-0.2699` n `21`; unknown avg `1.966` n `1464`
- 24h: commodity avg `-0.6484` n `13`; crypto_alt avg `1.7051` n `240`; crypto_major avg `0.194` n `8`; equity avg `-0.6368` n `206`; fx avg `-0.2134` n `6`; index avg `-0.0157` n `27`; metal avg `-0.6716` n `21`; unknown avg `0.9574` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1687`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1584`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal

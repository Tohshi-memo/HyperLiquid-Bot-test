# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T16:07:30.749232+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0169` n `13`; crypto_alt avg `-0.1542` n `240`; crypto_major avg `-0.2374` n `8`; equity avg `0.0187` n `198`; fx avg `-0.0033` n `6`; index avg `0.0026` n `27`; metal avg `0.0133` n `21`; unknown avg `54.7364` n `1336`
- 1h: commodity avg `-0.0383` n `13`; crypto_alt avg `-0.0348` n `240`; crypto_major avg `-0.2203` n `8`; equity avg `-0.0047` n `198`; fx avg `-0.0181` n `6`; index avg `-0.0019` n `27`; metal avg `-0.1612` n `21`; unknown avg `54.1099` n `1334`
- 4h: commodity avg `-0.2439` n `13`; crypto_alt avg `0.9988` n `240`; crypto_major avg `1.2111` n `8`; equity avg `0.5945` n `198`; fx avg `0.0353` n `6`; index avg `0.0626` n `27`; metal avg `0.007` n `21`; unknown avg `75.2928` n `1332`
- 24h: commodity avg `-0.5406` n `13`; crypto_alt avg `3.526` n `240`; crypto_major avg `4.3395` n `8`; equity avg `2.5789` n `197`; fx avg `0.0697` n `6`; index avg `0.1946` n `27`; metal avg `0.6987` n `21`; unknown avg `28.4822` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1261`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal

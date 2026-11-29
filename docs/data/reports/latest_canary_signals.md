# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T19:37:29.487322+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0164` n `13`; crypto_alt avg `-0.127` n `239`; crypto_major avg `-0.0943` n `8`; equity avg `0.0881` n `168`; fx avg `0.0045` n `6`; index avg `0.0098` n `27`; metal avg `-0.0145` n `21`; unknown avg `31.7801` n `1259`
- 1h: commodity avg `0.0307` n `13`; crypto_alt avg `-0.1575` n `239`; crypto_major avg `-0.1808` n `8`; equity avg `0.1303` n `168`; fx avg `-0.0084` n `6`; index avg `-0.0004` n `27`; metal avg `0.0285` n `20`; unknown avg `17.7049` n `1257`
- 4h: commodity avg `0.0856` n `13`; crypto_alt avg `0.4901` n `239`; crypto_major avg `0.4722` n `8`; equity avg `0.4463` n `168`; fx avg `-0.0155` n `6`; index avg `0.0444` n `27`; metal avg `0.0368` n `20`; unknown avg `30.5453` n `1209`
- 24h: commodity avg `0.0469` n `13`; crypto_alt avg `1.1913` n `239`; crypto_major avg `2.0541` n `8`; equity avg `2.036` n `168`; fx avg `0.0032` n `6`; index avg `0.2154` n `27`; metal avg `0.0877` n `20`; unknown avg `11.5736` n `1030`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1646`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1556`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.138`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal

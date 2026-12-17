# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T17:22:34.543563+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.1099` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.0747` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0687` n `13`; crypto_alt avg `0.2803` n `240`; crypto_major avg `0.0798` n `8`; equity avg `-0.142` n `170`; fx avg `-0.0278` n `6`; index avg `-0.0142` n `27`; metal avg `0.0471` n `21`; unknown avg `0.1524` n `1282`
- 1h: commodity avg `0.1767` n `13`; crypto_alt avg `1.3199` n `240`; crypto_major avg `1.2521` n `8`; equity avg `0.0637` n `170`; fx avg `-0.0031` n `6`; index avg `0.0296` n `27`; metal avg `0.0814` n `21`; unknown avg `-0.2569` n `1258`
- 4h: commodity avg `-0.0364` n `13`; crypto_alt avg `2.0516` n `240`; crypto_major avg `2.0383` n `8`; equity avg `1.9232` n `170`; fx avg `-0.0044` n `6`; index avg `0.2396` n `27`; metal avg `-0.0716` n `21`; unknown avg `-0.1886` n `1246`
- 24h: commodity avg `0.5262` n `13`; crypto_alt avg `7.3279` n `240`; crypto_major avg `7.7465` n `8`; equity avg `6.7542` n `170`; fx avg `-0.1499` n `6`; index avg `0.6205` n `27`; metal avg `0.9989` n `21`; unknown avg `8.0993` n `1098`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1748`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.169`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1675`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.149`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1428`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.065`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0561`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T22:52:39.449124+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0051` n `13`; crypto_alt avg `0.2559` n `240`; crypto_major avg `0.156` n `8`; equity avg `0.0706` n `169`; fx avg `0.0` n `6`; index avg `0.0038` n `27`; metal avg `-0.0047` n `21`; unknown avg `1.1623` n `1278`
- 1h: commodity avg `-0.0267` n `13`; crypto_alt avg `0.2104` n `240`; crypto_major avg `-0.3075` n `8`; equity avg `-0.0808` n `169`; fx avg `0.0082` n `6`; index avg `-0.0141` n `27`; metal avg `-0.0275` n `21`; unknown avg `1.3324` n `1258`
- 4h: commodity avg `0.2356` n `13`; crypto_alt avg `0.3602` n `240`; crypto_major avg `-0.3299` n `8`; equity avg `-0.5712` n `169`; fx avg `-0.0222` n `6`; index avg `-0.089` n `27`; metal avg `-0.1562` n `21`; unknown avg `0.8818` n `1216`
- 24h: commodity avg `-0.1887` n `13`; crypto_alt avg `0.5755` n `240`; crypto_major avg `0.8608` n `8`; equity avg `-0.5459` n `169`; fx avg `0.2396` n `6`; index avg `-0.2317` n `27`; metal avg `0.4109` n `21`; unknown avg `44.2307` n `1129`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1498`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1302`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.124`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal

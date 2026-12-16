# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T09:52:37.690137+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1335` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0863` n `13`; crypto_alt avg `0.0293` n `240`; crypto_major avg `0.0895` n `8`; equity avg `-0.0392` n `169`; fx avg `-0.0085` n `6`; index avg `-0.007` n `27`; metal avg `0.026` n `21`; unknown avg `0.1009` n `1278`
- 1h: commodity avg `0.0717` n `13`; crypto_alt avg `-0.4256` n `240`; crypto_major avg `-0.7351` n `8`; equity avg `-0.0297` n `169`; fx avg `0.0293` n `6`; index avg `0.0087` n `27`; metal avg `-0.0887` n `21`; unknown avg `3.5403` n `1262`
- 4h: commodity avg `0.0357` n `13`; crypto_alt avg `-0.883` n `240`; crypto_major avg `-1.092` n `8`; equity avg `0.1788` n `169`; fx avg `0.0148` n `6`; index avg `0.0415` n `27`; metal avg `-0.1997` n `21`; unknown avg `0.1535` n `1186`
- 24h: commodity avg `0.0559` n `13`; crypto_alt avg `-0.0103` n `240`; crypto_major avg `0.0477` n `8`; equity avg `0.5049` n `169`; fx avg `0.1239` n `6`; index avg `-0.0517` n `27`; metal avg `-0.4111` n `21`; unknown avg `43.882` n `1144`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1629`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.159`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1371`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1367`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1224`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal

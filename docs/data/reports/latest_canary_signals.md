# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T22:29:41.406557+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.7081` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.52` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-2.1522` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.1466` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.8005` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0945` n `13`; crypto_alt avg `-0.0525` n `240`; crypto_major avg `0.1642` n `8`; equity avg `0.0117` n `212`; fx avg `-0.002` n `6`; index avg `-0.0018` n `27`; metal avg `-0.0001` n `21`; unknown avg `0.0703` n `1505`
- 1h: commodity avg `0.1039` n `13`; crypto_alt avg `-0.1194` n `240`; crypto_major avg `-0.1939` n `8`; equity avg `-0.0253` n `212`; fx avg `-0.0208` n `6`; index avg `0.0053` n `27`; metal avg `0.002` n `21`; unknown avg `0.2065` n `1457`
- 4h: commodity avg `0.5152` n `13`; crypto_alt avg `-2.0117` n `240`; crypto_major avg `-2.1929` n `8`; equity avg `-0.3924` n `212`; fx avg `-0.0245` n `6`; index avg `-0.0463` n `27`; metal avg `-0.0407` n `21`; unknown avg `0.8253` n `1197`
- 24h: commodity avg `0.5743` n `13`; crypto_alt avg `-0.7644` n `240`; crypto_major avg `-1.8976` n `8`; equity avg `-0.2877` n `212`; fx avg `0.0093` n `6`; index avg `-0.0326` n `27`; metal avg `-0.1036` n `21`; unknown avg `0.6666` n `1082`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1329`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1252`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T23:22:35.348460+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.3634` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.3455` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.2668` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.6238` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.3042` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0295` n `13`; crypto_alt avg `0.4145` n `240`; crypto_major avg `0.5711` n `8`; equity avg `0.2017` n `169`; fx avg `0.0066` n `6`; index avg `0.0233` n `27`; metal avg `0.0058` n `21`; unknown avg `0.6764` n `1279`
- 1h: commodity avg `0.0674` n `13`; crypto_alt avg `-0.8103` n `240`; crypto_major avg `-1.2817` n `8`; equity avg `-0.0747` n `169`; fx avg `-0.0072` n `6`; index avg `0.0225` n `27`; metal avg `-0.0409` n `21`; unknown avg `1.7967` n `1255`
- 4h: commodity avg `-0.1314` n `13`; crypto_alt avg `-2.133` n `240`; crypto_major avg `-2.3982` n `8`; equity avg `-0.7744` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0348` n `27`; metal avg `-0.0527` n `21`; unknown avg `0.5909` n `1201`
- 24h: commodity avg `-0.1156` n `13`; crypto_alt avg `-3.0693` n `240`; crypto_major avg `-3.3238` n `8`; equity avg `-1.8807` n `169`; fx avg `-0.1391` n `6`; index avg `-0.1528` n `27`; metal avg `-0.9233` n `21`; unknown avg `0.3177` n `983`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1442`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal

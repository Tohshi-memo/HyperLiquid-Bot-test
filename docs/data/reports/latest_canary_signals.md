# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T14:52:28.500538+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_equity_divergence: score `-2.1261` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_equity_divergence: score `-1.7702` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0293` n `13`; crypto_alt avg `0.0463` n `240`; crypto_major avg `-0.1799` n `8`; equity avg `0.4421` n `169`; fx avg `-0.0119` n `6`; index avg `0.0403` n `27`; metal avg `0.0407` n `21`; unknown avg `0.0313` n `1279`
- 1h: commodity avg `0.1399` n `13`; crypto_alt avg `-0.2343` n `240`; crypto_major avg `-0.4106` n `8`; equity avg `1.7155` n `169`; fx avg `-0.0412` n `6`; index avg `0.1221` n `27`; metal avg `-0.2225` n `21`; unknown avg `0.5201` n `1261`
- 4h: commodity avg `-0.1775` n `13`; crypto_alt avg `0.0002` n `240`; crypto_major avg `0.1681` n `8`; equity avg `1.9383` n `169`; fx avg `-0.103` n `6`; index avg `0.167` n `27`; metal avg `0.1137` n `21`; unknown avg `0.5424` n `1251`
- 24h: commodity avg `0.0686` n `13`; crypto_alt avg `-0.3643` n `240`; crypto_major avg `-0.7605` n `8`; equity avg `0.8114` n `169`; fx avg `-0.0774` n `6`; index avg `0.0869` n `27`; metal avg `-0.5156` n `21`; unknown avg `1.4349` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1612`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal

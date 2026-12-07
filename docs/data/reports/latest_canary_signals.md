# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T13:52:31.168302+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.8287` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.7751` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.737` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0407` n `13`; crypto_alt avg `-0.1154` n `240`; crypto_major avg `-0.2382` n `8`; equity avg `-0.1627` n `169`; fx avg `0.0065` n `6`; index avg `-0.0195` n `27`; metal avg `0.0094` n `21`; unknown avg `-0.1852` n `1272`
- 1h: commodity avg `0.0891` n `13`; crypto_alt avg `-0.0133` n `240`; crypto_major avg `-0.5754` n `8`; equity avg `-0.2387` n `169`; fx avg `0.0266` n `6`; index avg `-0.0331` n `27`; metal avg `0.085` n `21`; unknown avg `0.3087` n `1254`
- 4h: commodity avg `-0.2142` n `13`; crypto_alt avg `-1.7114` n `240`; crypto_major avg `-2.9893` n `8`; equity avg `-1.8469` n `169`; fx avg `0.0259` n `6`; index avg `-0.1606` n `27`; metal avg `-0.2523` n `21`; unknown avg `0.6997` n `1242`
- 24h: commodity avg `-0.234` n `13`; crypto_alt avg `0.5434` n `240`; crypto_major avg `0.4193` n `8`; equity avg `-2.1339` n `169`; fx avg `-0.0547` n `6`; index avg `-0.1427` n `27`; metal avg `-0.2492` n `21`; unknown avg `159.9828` n `1029`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1245`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal

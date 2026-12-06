# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T02:52:25.782754+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.1773` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.1575` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.1018` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `0.1939` n `240`; crypto_major avg `0.2924` n `8`; equity avg `0.0298` n `169`; fx avg `-0.0036` n `6`; index avg `0.0038` n `27`; metal avg `0.0167` n `21`; unknown avg `2.1823` n `1271`
- 1h: commodity avg `0.0045` n `13`; crypto_alt avg `0.3037` n `240`; crypto_major avg `1.2087` n `8`; equity avg `0.0976` n `169`; fx avg `0.0083` n `6`; index avg `0.0139` n `27`; metal avg `0.0055` n `21`; unknown avg `21.2527` n `1249`
- 4h: commodity avg `0.0298` n `13`; crypto_alt avg `0.8942` n `240`; crypto_major avg `2.1873` n `8`; equity avg `0.0855` n `169`; fx avg `0.0057` n `6`; index avg `-0.0825` n `27`; metal avg `0.01` n `21`; unknown avg `0.4405` n `1223`
- 24h: commodity avg `0.1129` n `13`; crypto_alt avg `2.7773` n `240`; crypto_major avg `2.3001` n `8`; equity avg `0.4848` n `169`; fx avg `0.0205` n `6`; index avg `-0.0504` n `27`; metal avg `-0.0421` n `21`; unknown avg `251.2513` n `1042`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1248`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal

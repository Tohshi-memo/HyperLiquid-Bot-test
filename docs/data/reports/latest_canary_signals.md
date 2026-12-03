# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T14:07:38.711632+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_commodity_crypto_divergence: score `3.0271` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.9373` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `2.3261` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.197` n `13`; crypto_alt avg `0.9164` n `240`; crypto_major avg `1.2219` n `8`; equity avg `0.1083` n `168`; fx avg `-0.0164` n `6`; index avg `0.0036` n `27`; metal avg `-0.0167` n `21`; unknown avg `1.4724` n `1248`
- 1h: commodity avg `-0.1961` n `13`; crypto_alt avg `2.1514` n `240`; crypto_major avg `2.831` n `8`; equity avg `0.5049` n `168`; fx avg `-0.0293` n `6`; index avg `0.0385` n `27`; metal avg `-0.1063` n `21`; unknown avg `165.8356` n `1255`
- 4h: commodity avg `-0.2873` n `13`; crypto_alt avg `1.9852` n `240`; crypto_major avg `0.4329` n `8`; equity avg `-0.0317` n `168`; fx avg `-0.0194` n `6`; index avg `0.0044` n `27`; metal avg `0.0398` n `21`; unknown avg `83.6295` n `1191`
- 24h: commodity avg `-0.6539` n `13`; crypto_alt avg `-3.7635` n `240`; crypto_major avg `-6.7522` n `8`; equity avg `1.1225` n `168`; fx avg `-0.2667` n `6`; index avg `0.0521` n `27`; metal avg `0.537` n `21`; unknown avg `166.8752` n `995`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0559`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0501`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0469`, n `668`, weak_sample_signal

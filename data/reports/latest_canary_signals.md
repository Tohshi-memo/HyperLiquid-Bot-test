# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T20:37:27.284274+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_equity_divergence: score `2.2065` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_commodity_crypto_divergence: score `2.1459` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.1235` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.0345` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.0223` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.9026` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0341` n `13`; crypto_alt avg `0.8342` n `240`; crypto_major avg `1.214` n `8`; equity avg `0.1664` n `188`; fx avg `0.002` n `6`; index avg `0.0108` n `27`; metal avg `0.0511` n `21`; unknown avg `17.0898` n `1364`
- 1h: commodity avg `-0.0198` n `13`; crypto_alt avg `1.6345` n `240`; crypto_major avg `2.0147` n `8`; equity avg `-0.1918` n `188`; fx avg `-0.0037` n `6`; index avg `-0.0078` n `27`; metal avg `-0.0076` n `21`; unknown avg `21.4162` n `1332`
- 4h: commodity avg `-0.0154` n `13`; crypto_alt avg `1.609` n `240`; crypto_major avg `2.1305` n `8`; equity avg `0.2279` n `188`; fx avg `0.0235` n `6`; index avg `0.0427` n `27`; metal avg `0.007` n `21`; unknown avg `8.7486` n `1330`
- 24h: commodity avg `0.7525` n `13`; crypto_alt avg `0.966` n `240`; crypto_major avg `2.8268` n `8`; equity avg `-2.5341` n `188`; fx avg `0.0769` n `6`; index avg `-0.2003` n `27`; metal avg `-0.2249` n `21`; unknown avg `1.9118` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1291`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1225`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal

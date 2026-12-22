# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T22:07:36.353894+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `6.3679` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `6.1698` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `4.9877` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.34` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `1.6721` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0101` n `13`; crypto_alt avg `0.5588` n `240`; crypto_major avg `0.5874` n `8`; equity avg `0.0444` n `188`; fx avg `-0.0088` n `6`; index avg `-0.0035` n `27`; metal avg `0.0469` n `21`; unknown avg `4.0722` n `1344`
- 1h: commodity avg `-0.0161` n `13`; crypto_alt avg `1.6543` n `240`; crypto_major avg `1.7539` n `8`; equity avg `0.4048` n `188`; fx avg `-0.0083` n `6`; index avg `0.0206` n `27`; metal avg `0.0818` n `21`; unknown avg `1.8936` n `1332`
- 4h: commodity avg `0.0405` n `13`; crypto_alt avg `5.0202` n `240`; crypto_major avg `6.4084` n `8`; equity avg `1.4207` n `188`; fx avg `-0.0135` n `6`; index avg `0.1107` n `27`; metal avg `0.2386` n `21`; unknown avg `11.4397` n `1188`
- 24h: commodity avg `0.7028` n `13`; crypto_alt avg `3.2645` n `240`; crypto_major avg `5.446` n `8`; equity avg `-1.8153` n `188`; fx avg `0.0621` n `6`; index avg `-0.1755` n `27`; metal avg `-0.1465` n `21`; unknown avg `6.876` n `1014`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1339`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1259`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal

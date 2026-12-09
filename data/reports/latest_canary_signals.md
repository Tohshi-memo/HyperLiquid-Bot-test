# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T19:52:32.866363+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.57` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.4497` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.2943` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.179` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.6455` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.6009` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0552` n `13`; crypto_alt avg `0.5139` n `240`; crypto_major avg `0.4308` n `8`; equity avg `0.0897` n `169`; fx avg `0.0459` n `6`; index avg `0.0206` n `27`; metal avg `0.2038` n `21`; unknown avg `-0.5062` n `1274`
- 1h: commodity avg `-0.0078` n `13`; crypto_alt avg `-0.9956` n `240`; crypto_major avg `-1.6976` n `8`; equity avg `-0.4908` n `169`; fx avg `-0.0167` n `6`; index avg `-0.0521` n `27`; metal avg `-0.0967` n `21`; unknown avg `1.3195` n `1256`
- 4h: commodity avg `0.0445` n `13`; crypto_alt avg `-1.8571` n `240`; crypto_major avg `-2.4052` n `8`; equity avg `-1.0606` n `169`; fx avg `-0.0124` n `6`; index avg `-0.1109` n `27`; metal avg `-0.2262` n `21`; unknown avg `1.641` n `1248`
- 24h: commodity avg `-0.1957` n `13`; crypto_alt avg `-0.837` n `240`; crypto_major avg `1.7965` n `8`; equity avg `1.1586` n `169`; fx avg `0.1029` n `6`; index avg `0.0384` n `27`; metal avg `0.0868` n `21`; unknown avg `140.8188` n `1079`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1329`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal

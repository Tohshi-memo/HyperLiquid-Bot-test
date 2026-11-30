# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T23:37:27.797198+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.7296` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.6571` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.1194` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0054` n `13`; crypto_alt avg `0.1166` n `239`; crypto_major avg `0.1495` n `8`; equity avg `-0.1099` n `168`; fx avg `-0.0003` n `6`; index avg `-0.0134` n `27`; metal avg `-0.0231` n `21`; unknown avg `7.8444` n `1267`
- 1h: commodity avg `-0.0719` n `13`; crypto_alt avg `0.901` n `239`; crypto_major avg `1.0935` n `8`; equity avg `0.37` n `168`; fx avg `0.0044` n `6`; index avg `0.0528` n `27`; metal avg `0.044` n `21`; unknown avg `1.0375` n `1265`
- 4h: commodity avg `0.0762` n `13`; crypto_alt avg `2.2882` n `239`; crypto_major avg `2.7333` n `8`; equity avg `0.6139` n `168`; fx avg `0.0076` n `6`; index avg `0.0307` n `27`; metal avg `0.0037` n `21`; unknown avg `60.2732` n `1203`
- 24h: commodity avg `-0.295` n `13`; crypto_alt avg `2.2415` n `239`; crypto_major avg `1.8758` n `8`; equity avg `2.9099` n `168`; fx avg `-0.2484` n `6`; index avg `0.3005` n `27`; metal avg `-0.5521` n `21`; unknown avg `245.2595` n `1075`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0556`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0522`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0515`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0451`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0449`, n `668`, weak_sample_signal

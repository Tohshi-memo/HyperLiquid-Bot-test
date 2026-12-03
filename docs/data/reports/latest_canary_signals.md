# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T16:07:27.230919+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `5.3445` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `5.1431` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `2.4956` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.4876` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.7217` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0506` n `13`; crypto_alt avg `0.286` n `240`; crypto_major avg `0.3911` n `8`; equity avg `0.9949` n `168`; fx avg `0.0186` n `6`; index avg `0.1129` n `27`; metal avg `0.131` n `21`; unknown avg `0.009` n `1236`
- 1h: commodity avg `0.0984` n `13`; crypto_alt avg `1.571` n `240`; crypto_major avg `2.586` n `8`; equity avg `1.899` n `168`; fx avg `0.0537` n `6`; index avg `0.1594` n `27`; metal avg `0.0904` n `21`; unknown avg `5.6068` n `1238`
- 4h: commodity avg `0.016` n `13`; crypto_alt avg `4.604` n `240`; crypto_major avg `5.3605` n `8`; equity avg `3.6388` n `168`; fx avg `0.0257` n `6`; index avg `0.2977` n `27`; metal avg `0.2174` n `21`; unknown avg `13.5784` n `1243`
- 24h: commodity avg `-0.4216` n `13`; crypto_alt avg `-1.3836` n `240`; crypto_major avg `-4.1136` n `8`; equity avg `3.2408` n `168`; fx avg `-0.1508` n `6`; index avg `0.2768` n `27`; metal avg `0.6827` n `21`; unknown avg `265.9251` n `999`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0589`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0535`, n `668`, weak_sample_signal

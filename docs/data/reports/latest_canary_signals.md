# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T22:52:27.664000+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.7377` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.6975` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- polymarket_volume_spike: score `2.13` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `1.9832` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0032` n `13`; crypto_alt avg `-0.6345` n `240`; crypto_major avg `-0.6789` n `8`; equity avg `-0.0435` n `169`; fx avg `-0.0138` n `6`; index avg `-0.0062` n `27`; metal avg `0.0024` n `21`; unknown avg `2.1273` n `1267`
- 1h: commodity avg `-0.0031` n `13`; crypto_alt avg `0.3136` n `240`; crypto_major avg `0.3481` n `8`; equity avg `0.2395` n `169`; fx avg `-0.0045` n `6`; index avg `0.0226` n `27`; metal avg `0.0307` n `21`; unknown avg `57.3295` n `1249`
- 4h: commodity avg `-0.1811` n `13`; crypto_alt avg `1.7961` n `240`; crypto_major avg `2.5566` n `8`; equity avg `0.5734` n `169`; fx avg `-0.0174` n `6`; index avg `0.0776` n `27`; metal avg `-0.1409` n `21`; unknown avg `14.5809` n `1221`
- 24h: commodity avg `-0.4531` n `13`; crypto_alt avg `-1.9431` n `240`; crypto_major avg `-3.5707` n `8`; equity avg `3.2247` n `169`; fx avg `-0.1852` n `6`; index avg `0.3084` n `27`; metal avg `0.4011` n `21`; unknown avg `158.5998` n `1026`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0536`, n `668`, weak_sample_signal

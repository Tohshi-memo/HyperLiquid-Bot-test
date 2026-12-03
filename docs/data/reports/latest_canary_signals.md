# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T15:37:32.716151+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `4.0468` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.7933` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.7724` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0338` n `13`; crypto_alt avg `0.1196` n `240`; crypto_major avg `-0.082` n `8`; equity avg `0.0699` n `168`; fx avg `-0.0015` n `6`; index avg `0.0078` n `27`; metal avg `-0.0706` n `21`; unknown avg `0.1982` n `1268`
- 1h: commodity avg `-0.0085` n `13`; crypto_alt avg `0.1691` n `240`; crypto_major avg `0.6983` n `8`; equity avg `0.4851` n `168`; fx avg `0.0189` n `6`; index avg `0.0603` n `27`; metal avg `-0.0635` n `21`; unknown avg `9.1742` n `1254`
- 4h: commodity avg `-0.0907` n `13`; crypto_alt avg `4.4566` n `240`; crypto_major avg `3.9561` n `8`; equity avg `2.1837` n `168`; fx avg `-0.0211` n `6`; index avg `0.2137` n `27`; metal avg `0.1628` n `21`; unknown avg `22.8368` n `1235`
- 24h: commodity avg `-0.6339` n `13`; crypto_alt avg `-1.5762` n `240`; crypto_major avg `-4.6293` n `8`; equity avg `2.2016` n `168`; fx avg `-0.1982` n `6`; index avg `0.1699` n `27`; metal avg `0.656` n `21`; unknown avg `265.2437` n `1001`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0582`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0513`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0479`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0468`, n `668`, weak_sample_signal

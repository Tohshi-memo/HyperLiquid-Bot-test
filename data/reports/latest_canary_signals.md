# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T21:22:32.139776+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `5.2365` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `5.1406` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `4.0574` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `3.6913` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `3.6046` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `2.937` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0052` n `13`; crypto_alt avg `0.5066` n `240`; crypto_major avg `0.6485` n `8`; equity avg `0.1287` n `188`; fx avg `-0.0011` n `6`; index avg `0.0055` n `27`; metal avg `0.0133` n `21`; unknown avg `-0.1075` n `1366`
- 1h: commodity avg `0.0138` n `13`; crypto_alt avg `2.3943` n `240`; crypto_major avg `3.7051` n `8`; equity avg `0.7681` n `188`; fx avg `-0.0039` n `6`; index avg `0.0506` n `27`; metal avg `0.1005` n `21`; unknown avg `8.4612` n `1210`
- 4h: commodity avg `0.0335` n `13`; crypto_alt avg `3.5963` n `240`; crypto_major avg `5.27` n `8`; equity avg `1.2126` n `188`; fx avg `0.0039` n `6`; index avg `0.1066` n `27`; metal avg `0.1294` n `21`; unknown avg `9.0684` n `1204`
- 24h: commodity avg `0.7279` n `13`; crypto_alt avg `1.8691` n `240`; crypto_major avg `4.6736` n `8`; equity avg `-2.203` n `188`; fx avg `0.0693` n `6`; index avg `-0.1946` n `27`; metal avg `-0.212` n `21`; unknown avg `3.9024` n `1014`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1319`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0663`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal

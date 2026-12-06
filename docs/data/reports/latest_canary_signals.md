# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T02:56:38.036070+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8333` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.7667` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0004` n `13`; crypto_alt avg `0.0342` n `240`; crypto_major avg `-0.0539` n `8`; equity avg `0.0099` n `169`; fx avg `-0.0057` n `6`; index avg `0.0027` n `27`; metal avg `0.0056` n `21`; unknown avg `0.1046` n `1269`
- 1h: commodity avg `0.0026` n `13`; crypto_alt avg `0.1436` n `240`; crypto_major avg `0.8582` n `8`; equity avg `0.0776` n `169`; fx avg `0.0062` n `6`; index avg `0.0128` n `27`; metal avg `-0.0057` n `21`; unknown avg `0.205` n `1247`
- 4h: commodity avg `0.0279` n `13`; crypto_alt avg `0.7328` n `240`; crypto_major avg `1.8322` n `8`; equity avg `0.0655` n `169`; fx avg `0.0036` n `6`; index avg `-0.0837` n `27`; metal avg `-0.0011` n `21`; unknown avg `0.3772` n `1219`
- 24h: commodity avg `0.111` n `13`; crypto_alt avg `2.6118` n `240`; crypto_major avg `1.943` n `8`; equity avg `0.4648` n `169`; fx avg `0.0185` n `6`; index avg `-0.0516` n `27`; metal avg `-0.0532` n `21`; unknown avg `251.2365` n `1042`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1247`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal

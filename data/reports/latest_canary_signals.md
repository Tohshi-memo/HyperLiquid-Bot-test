# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T13:07:34.071233+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.9294` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.7951` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0292` n `13`; crypto_alt avg `-0.2798` n `240`; crypto_major avg `-0.1691` n `8`; equity avg `-0.0308` n `169`; fx avg `0.0042` n `6`; index avg `0.001` n `27`; metal avg `-0.0225` n `21`; unknown avg `0.0647` n `1264`
- 1h: commodity avg `0.0628` n `13`; crypto_alt avg `0.5696` n `240`; crypto_major avg `0.7672` n `8`; equity avg `0.4081` n `169`; fx avg `0.0273` n `6`; index avg `0.0486` n `27`; metal avg `0.0933` n `21`; unknown avg `0.618` n `1264`
- 4h: commodity avg `0.0316` n `13`; crypto_alt avg `1.1718` n `240`; crypto_major avg `1.9381` n `8`; equity avg `0.143` n `169`; fx avg `0.0287` n `6`; index avg `0.0155` n `27`; metal avg `0.0087` n `21`; unknown avg `0.6696` n `1250`
- 24h: commodity avg `-0.3073` n `13`; crypto_alt avg `-2.4985` n `240`; crypto_major avg `-1.7979` n `8`; equity avg `-0.6895` n `169`; fx avg `0.13` n `6`; index avg `-0.1207` n `27`; metal avg `-0.0933` n `21`; unknown avg `0.0966` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1574`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1386`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal

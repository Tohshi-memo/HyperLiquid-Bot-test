# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T21:52:34.566124+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `5.6981` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `5.5121` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `4.3601` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `1.7233` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0005` n `13`; crypto_alt avg `0.6627` n `240`; crypto_major avg `0.7555` n `8`; equity avg `0.1987` n `188`; fx avg `0.0024` n `6`; index avg `0.0173` n `27`; metal avg `0.0365` n `21`; unknown avg `2.6735` n `1367`
- 1h: commodity avg `-0.0264` n `13`; crypto_alt avg `1.3669` n `240`; crypto_major avg `1.7637` n `8`; equity avg `0.6389` n `188`; fx avg `-0.0068` n `6`; index avg `0.0484` n `27`; metal avg `0.0404` n `21`; unknown avg `86.1645` n `1206`
- 4h: commodity avg `-0.014` n `13`; crypto_alt avg `4.2613` n `240`; crypto_major avg `5.6841` n `8`; equity avg `1.324` n `188`; fx avg `0.0058` n `6`; index avg `0.1136` n `27`; metal avg `0.172` n `21`; unknown avg `10.8817` n `1192`
- 24h: commodity avg `0.6931` n `13`; crypto_alt avg `2.6993` n `240`; crypto_major avg `5.1058` n `8`; equity avg `-1.8924` n `188`; fx avg `0.0688` n `6`; index avg `-0.1691` n `27`; metal avg `-0.1916` n `21`; unknown avg `5.9549` n `1016`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1334`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1253`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0681`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal

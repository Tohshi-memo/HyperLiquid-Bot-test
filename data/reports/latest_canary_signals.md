# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T21:37:30.762679+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0222` n `13`; crypto_alt avg `0.1018` n `240`; crypto_major avg `0.1631` n `8`; equity avg `0.123` n `170`; fx avg `0.0091` n `6`; index avg `0.0149` n `27`; metal avg `0.017` n `21`; unknown avg `0.0764` n `1270`
- 1h: commodity avg `-0.0261` n `13`; crypto_alt avg `-0.1515` n `240`; crypto_major avg `-0.2626` n `8`; equity avg `-0.0252` n `170`; fx avg `0.0099` n `6`; index avg `-0.0082` n `27`; metal avg `0.0458` n `21`; unknown avg `2.3338` n `1222`
- 4h: commodity avg `0.1182` n `13`; crypto_alt avg `1.39` n `240`; crypto_major avg `1.5842` n `8`; equity avg `2.0801` n `170`; fx avg `0.0094` n `6`; index avg `0.2068` n `27`; metal avg `0.3369` n `21`; unknown avg `4.3897` n `1210`
- 24h: commodity avg `0.819` n `13`; crypto_alt avg `-0.7897` n `240`; crypto_major avg `-2.4011` n `8`; equity avg `3.463` n `170`; fx avg `-0.0125` n `6`; index avg `0.3694` n `27`; metal avg `-0.2871` n `21`; unknown avg `3.2742` n `1133`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0694`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0585`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0562`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0508`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.048`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0441`, n `668`, weak_sample_signal

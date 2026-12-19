# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T02:07:32.686081+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8693` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0177` n `13`; crypto_alt avg `0.0962` n `240`; crypto_major avg `-0.0134` n `8`; equity avg `0.0045` n `170`; fx avg `0.0031` n `6`; index avg `0.0098` n `27`; metal avg `0.0037` n `21`; unknown avg `-0.1899` n `1261`
- 1h: commodity avg `-0.0145` n `13`; crypto_alt avg `1.0451` n `240`; crypto_major avg `1.3976` n `8`; equity avg `0.1981` n `170`; fx avg `0.0056` n `6`; index avg `0.0178` n `27`; metal avg `0.0276` n `21`; unknown avg `9.6646` n `1261`
- 4h: commodity avg `-0.0606` n `13`; crypto_alt avg `1.3068` n `240`; crypto_major avg `1.8923` n `8`; equity avg `0.5958` n `170`; fx avg `0.0223` n `6`; index avg `0.0401` n `27`; metal avg `0.023` n `21`; unknown avg `5.8114` n `1227`
- 24h: commodity avg `-0.0746` n `13`; crypto_alt avg `3.0873` n `240`; crypto_major avg `5.0832` n `8`; equity avg `3.4862` n `170`; fx avg `0.0264` n `6`; index avg `0.2975` n `27`; metal avg `-0.0647` n `21`; unknown avg `212.1915` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal

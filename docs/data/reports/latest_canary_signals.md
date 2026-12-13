# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T23:52:31.280969+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0105` n `13`; crypto_alt avg `-0.0238` n `240`; crypto_major avg `-0.0969` n `8`; equity avg `-0.154` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0393` n `27`; metal avg `-0.0257` n `21`; unknown avg `-0.1995` n `1275`
- 1h: commodity avg `0.0704` n `13`; crypto_alt avg `-0.0627` n `240`; crypto_major avg `-0.2349` n `8`; equity avg `-0.189` n `169`; fx avg `-0.0121` n `6`; index avg `-0.0168` n `27`; metal avg `0.0224` n `21`; unknown avg `279.8415` n `1253`
- 4h: commodity avg `-0.0037` n `13`; crypto_alt avg `-0.4858` n `240`; crypto_major avg `-0.3102` n `8`; equity avg `-0.181` n `169`; fx avg `0.0197` n `6`; index avg `-0.0076` n `27`; metal avg `0.0032` n `21`; unknown avg `0.321` n `1185`
- 24h: commodity avg `0.0357` n `13`; crypto_alt avg `0.0917` n `240`; crypto_major avg `0.9168` n `8`; equity avg `0.1385` n `169`; fx avg `0.018` n `6`; index avg `0.039` n `27`; metal avg `0.0523` n `21`; unknown avg `0.2656` n `1046`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1467`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.144`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1314`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal

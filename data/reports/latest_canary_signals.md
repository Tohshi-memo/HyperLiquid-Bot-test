# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T11:22:31.280461+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.56` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0992` n `13`; crypto_alt avg `0.4772` n `240`; crypto_major avg `0.246` n `8`; equity avg `0.0023` n `206`; fx avg `-0.0074` n `6`; index avg `-0.0059` n `27`; metal avg `-0.0307` n `21`; unknown avg `0.0775` n `1322`
- 1h: commodity avg `0.0283` n `13`; crypto_alt avg `0.1642` n `240`; crypto_major avg `0.0887` n `8`; equity avg `0.1758` n `206`; fx avg `-0.0332` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0328` n `21`; unknown avg `2.1829` n `1298`
- 4h: commodity avg `0.1808` n `13`; crypto_alt avg `0.3872` n `240`; crypto_major avg `0.5396` n `8`; equity avg `0.3109` n `206`; fx avg `0.0378` n `6`; index avg `0.0235` n `27`; metal avg `-0.0258` n `21`; unknown avg `5.8562` n `1156`
- 24h: commodity avg `-0.2745` n `13`; crypto_alt avg `-3.226` n `240`; crypto_major avg `-2.5775` n `8`; equity avg `-1.8917` n `206`; fx avg `0.1039` n `6`; index avg `-0.149` n `27`; metal avg `-0.3985` n `21`; unknown avg `4.6652` n `1001`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0677`, n `668`, weak_sample_signal

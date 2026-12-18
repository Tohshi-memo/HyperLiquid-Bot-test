# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T10:07:29.524971+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0687` n `13`; crypto_alt avg `-0.0563` n `240`; crypto_major avg `-0.1848` n `8`; equity avg `-0.043` n `170`; fx avg `0.0033` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0072` n `21`; unknown avg `0.1677` n `1265`
- 1h: commodity avg `0.0853` n `13`; crypto_alt avg `-0.322` n `240`; crypto_major avg `-0.3596` n `8`; equity avg `0.2697` n `170`; fx avg `0.0238` n `6`; index avg `0.0421` n `27`; metal avg `-0.0839` n `21`; unknown avg `0.0194` n `1263`
- 4h: commodity avg `-0.2002` n `13`; crypto_alt avg `-0.5635` n `240`; crypto_major avg `-0.4974` n `8`; equity avg `0.8869` n `170`; fx avg `0.0748` n `6`; index avg `0.1189` n `27`; metal avg `-0.1987` n `21`; unknown avg `-0.3317` n `1165`
- 24h: commodity avg `-0.1977` n `13`; crypto_alt avg `0.5329` n `240`; crypto_major avg `-0.8651` n `8`; equity avg `1.1837` n `170`; fx avg `0.0265` n `6`; index avg `0.191` n `27`; metal avg `-0.2693` n `21`; unknown avg `280.3117` n `1112`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1271`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal

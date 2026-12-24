# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T01:37:33.787568+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0124` n `13`; crypto_alt avg `0.121` n `240`; crypto_major avg `0.005` n `8`; equity avg `0.0997` n `196`; fx avg `0.0011` n `6`; index avg `0.0152` n `27`; metal avg `0.0574` n `21`; unknown avg `0.3511` n `1366`
- 1h: commodity avg `0.0311` n `13`; crypto_alt avg `0.1511` n `240`; crypto_major avg `0.0142` n `8`; equity avg `-0.177` n `196`; fx avg `0.0298` n `6`; index avg `-0.0218` n `27`; metal avg `-0.0145` n `21`; unknown avg `0.6246` n `1346`
- 4h: commodity avg `-0.0371` n `13`; crypto_alt avg `0.403` n `240`; crypto_major avg `0.5181` n `8`; equity avg `-0.2818` n `196`; fx avg `-0.0123` n `6`; index avg `-0.044` n `27`; metal avg `-0.0474` n `21`; unknown avg `187.4015` n `1328`
- 24h: commodity avg `-0.6838` n `13`; crypto_alt avg `0.8307` n `240`; crypto_major avg `0.4522` n `8`; equity avg `1.7456` n `196`; fx avg `-0.0841` n `6`; index avg `0.156` n `27`; metal avg `0.3352` n `21`; unknown avg `2.4368` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1389`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal

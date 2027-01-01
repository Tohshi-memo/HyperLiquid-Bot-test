# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T18:52:34.251267+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0313` n `13`; crypto_alt avg `0.0076` n `240`; crypto_major avg `0.0366` n `8`; equity avg `0.0111` n `212`; fx avg `-0.0026` n `6`; index avg `-0.0018` n `27`; metal avg `0.0096` n `21`; unknown avg `0.4508` n `1507`
- 1h: commodity avg `0.1225` n `13`; crypto_alt avg `-0.4186` n `240`; crypto_major avg `-0.2648` n `8`; equity avg `-0.0353` n `212`; fx avg `0.0029` n `6`; index avg `-0.0014` n `27`; metal avg `0.0254` n `21`; unknown avg `14.0442` n `1439`
- 4h: commodity avg `0.1925` n `13`; crypto_alt avg `0.1305` n `240`; crypto_major avg `0.5167` n `8`; equity avg `0.0229` n `212`; fx avg `0.0067` n `6`; index avg `0.0037` n `27`; metal avg `0.0572` n `21`; unknown avg `9.3463` n `1409`
- 24h: commodity avg `0.1234` n `13`; crypto_alt avg `2.1145` n `240`; crypto_major avg `1.5856` n `8`; equity avg `0.6674` n `212`; fx avg `0.0321` n `6`; index avg `0.0583` n `27`; metal avg `-0.0578` n `21`; unknown avg `0.3197` n `1052`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1456`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1425`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1421`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1254`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal

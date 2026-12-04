# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T12:22:26.879971+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0043` n `13`; crypto_alt avg `0.6767` n `240`; crypto_major avg `0.9207` n `8`; equity avg `0.2232` n `169`; fx avg `-0.0033` n `6`; index avg `0.0108` n `27`; metal avg `-0.0534` n `21`; unknown avg `0.5971` n `1257`
- 1h: commodity avg `-0.2594` n `13`; crypto_alt avg `0.6181` n `240`; crypto_major avg `0.6764` n `8`; equity avg `0.1562` n `169`; fx avg `0.0112` n `6`; index avg `0.0229` n `27`; metal avg `-0.0089` n `21`; unknown avg `19.1411` n `1231`
- 4h: commodity avg `-0.3941` n `13`; crypto_alt avg `1.2302` n `240`; crypto_major avg `1.4907` n `8`; equity avg `1.1031` n `169`; fx avg `-0.0446` n `6`; index avg `0.1092` n `27`; metal avg `0.1388` n `21`; unknown avg `1.3991` n `1169`
- 24h: commodity avg `-0.7387` n `13`; crypto_alt avg `1.5954` n `240`; crypto_major avg `2.4109` n `8`; equity avg `0.6056` n `169`; fx avg `-0.0337` n `6`; index avg `-0.0547` n `27`; metal avg `-0.8318` n `21`; unknown avg `154.4664` n `1092`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T00:37:50.435352+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0012` n `13`; crypto_alt avg `0.1659` n `240`; crypto_major avg `0.1872` n `8`; equity avg `-0.0014` n `198`; fx avg `-0.0013` n `6`; index avg `0.0015` n `27`; metal avg `0.0077` n `21`; unknown avg `-0.0663` n `1376`
- 1h: commodity avg `0.0115` n `13`; crypto_alt avg `0.2257` n `240`; crypto_major avg `-0.1102` n `8`; equity avg `-0.0165` n `198`; fx avg `0.0027` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0558` n `21`; unknown avg `0.3282` n `1330`
- 4h: commodity avg `-0.0377` n `13`; crypto_alt avg `0.831` n `240`; crypto_major avg `0.5374` n `8`; equity avg `0.0864` n `198`; fx avg `0.0365` n `6`; index avg `0.0107` n `27`; metal avg `-0.0399` n `21`; unknown avg `150.2322` n `1142`
- 24h: commodity avg `0.0863` n `13`; crypto_alt avg `0.4956` n `240`; crypto_major avg `0.5721` n `8`; equity avg `-0.3065` n `198`; fx avg `-0.0069` n `6`; index avg `-0.0353` n `27`; metal avg `0.0436` n `21`; unknown avg `160.7953` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1151`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal

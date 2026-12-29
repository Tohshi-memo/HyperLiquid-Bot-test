# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T10:52:33.336251+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2303` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0146` n `13`; crypto_alt avg `-0.4207` n `240`; crypto_major avg `-0.403` n `8`; equity avg `0.0129` n `206`; fx avg `0.0133` n `6`; index avg `0.0059` n `27`; metal avg `0.0289` n `21`; unknown avg `2.1597` n `1407`
- 1h: commodity avg `-0.0855` n `13`; crypto_alt avg `-0.4748` n `240`; crypto_major avg `-0.6473` n `8`; equity avg `0.0137` n `206`; fx avg `0.0306` n `6`; index avg `0.013` n `27`; metal avg `-0.1011` n `21`; unknown avg `0.8563` n `1379`
- 4h: commodity avg `0.0219` n `13`; crypto_alt avg `-0.5123` n `240`; crypto_major avg `-1.2707` n `8`; equity avg `-0.3028` n `206`; fx avg `0.0313` n `6`; index avg `-0.0404` n `27`; metal avg `0.0413` n `21`; unknown avg `6.5039` n `1328`
- 24h: commodity avg `-0.3992` n `13`; crypto_alt avg `1.1546` n `240`; crypto_major avg `0.1737` n `8`; equity avg `1.4206` n `206`; fx avg `-0.0871` n `6`; index avg `0.153` n `27`; metal avg `0.4338` n `21`; unknown avg `1.4436` n `1036`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal

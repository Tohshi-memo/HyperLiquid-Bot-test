# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T08:22:35.114159+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1024` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0594` n `13`; crypto_alt avg `0.212` n `240`; crypto_major avg `0.4263` n `8`; equity avg `0.1343` n `206`; fx avg `0.0204` n `6`; index avg `0.0073` n `27`; metal avg `0.1024` n `21`; unknown avg `1.1626` n `1410`
- 1h: commodity avg `-0.0617` n `13`; crypto_alt avg `-0.3189` n `240`; crypto_major avg `-0.5068` n `8`; equity avg `-0.0176` n `206`; fx avg `0.0169` n `6`; index avg `0.0003` n `27`; metal avg `0.0795` n `21`; unknown avg `1.5992` n `1340`
- 4h: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.6775` n `240`; crypto_major avg `-1.0619` n `8`; equity avg `0.1625` n `206`; fx avg `-0.0251` n `6`; index avg `0.0405` n `27`; metal avg `0.1886` n `21`; unknown avg `2.0128` n `1308`
- 24h: commodity avg `-0.281` n `13`; crypto_alt avg `1.6204` n `240`; crypto_major avg `0.8367` n `8`; equity avg `2.047` n `206`; fx avg `-0.1112` n `6`; index avg `0.1945` n `27`; metal avg `0.492` n `21`; unknown avg `6.1438` n `1030`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal

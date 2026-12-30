# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T18:22:35.785742+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.6155` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.5436` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0888` n `13`; crypto_alt avg `-0.285` n `240`; crypto_major avg `-0.1281` n `8`; equity avg `-0.0296` n `206`; fx avg `-0.008` n `6`; index avg `-0.007` n `27`; metal avg `0.0381` n `21`; unknown avg `0.0381` n `1509`
- 1h: commodity avg `-0.0398` n `13`; crypto_alt avg `-0.5812` n `240`; crypto_major avg `-0.5405` n `8`; equity avg `-0.3207` n `206`; fx avg `-0.0001` n `6`; index avg `-0.0412` n `27`; metal avg `0.0134` n `21`; unknown avg `0.1157` n `1483`
- 4h: commodity avg `-0.3435` n `13`; crypto_alt avg `-1.7264` n `240`; crypto_major avg `-1.7961` n `8`; equity avg `-1.5249` n `206`; fx avg `-0.0006` n `6`; index avg `-0.1806` n `27`; metal avg `-0.2525` n `21`; unknown avg `14.4467` n `1448`
- 24h: commodity avg `-0.8276` n `13`; crypto_alt avg `1.6722` n `240`; crypto_major avg `0.4365` n `8`; equity avg `-1.1393` n `206`; fx avg `-0.0789` n `6`; index avg `-0.122` n `27`; metal avg `-0.3097` n `21`; unknown avg `1.2653` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1801`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1671`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1357`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1283`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1241`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T15:07:29.997859+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0105` n `13`; crypto_alt avg `-0.2281` n `240`; crypto_major avg `-0.3072` n `8`; equity avg `0.0088` n `206`; fx avg `-0.0052` n `6`; index avg `0.0046` n `27`; metal avg `0.0057` n `21`; unknown avg `-0.0977` n `1345`
- 1h: commodity avg `-0.0073` n `13`; crypto_alt avg `0.1044` n `240`; crypto_major avg `0.1366` n `8`; equity avg `0.111` n `206`; fx avg `-0.0125` n `6`; index avg `0.0168` n `27`; metal avg `0.0069` n `21`; unknown avg `1.3438` n `1347`
- 4h: commodity avg `0.0176` n `13`; crypto_alt avg `-0.2665` n `240`; crypto_major avg `-0.1938` n `8`; equity avg `0.1306` n `206`; fx avg `-0.0159` n `6`; index avg `0.0039` n `27`; metal avg `0.014` n `21`; unknown avg `1.9939` n `1327`
- 24h: commodity avg `-0.0377` n `13`; crypto_alt avg `-0.1995` n `240`; crypto_major avg `0.0322` n `8`; equity avg `0.5191` n `203`; fx avg `-0.0432` n `6`; index avg `0.02` n `27`; metal avg `0.0506` n `21`; unknown avg `2.8145` n `1049`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal

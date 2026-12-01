# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T23:22:37.848156+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2526` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0199` n `13`; crypto_alt avg `-0.1442` n `240`; crypto_major avg `-0.1439` n `8`; equity avg `0.1007` n `168`; fx avg `0.0075` n `6`; index avg `0.0025` n `27`; metal avg `0.0068` n `21`; unknown avg `157.7891` n `1266`
- 1h: commodity avg `-0.0441` n `13`; crypto_alt avg `-0.6999` n `240`; crypto_major avg `-0.5909` n `8`; equity avg `-0.2786` n `168`; fx avg `0.0019` n `6`; index avg `-0.0139` n `27`; metal avg `-0.0049` n `21`; unknown avg `-0.1096` n `1236`
- 4h: commodity avg `-0.043` n `13`; crypto_alt avg `-1.3696` n `240`; crypto_major avg `-1.2889` n `8`; equity avg `-1.0841` n `168`; fx avg `0.0118` n `6`; index avg `-0.0363` n `27`; metal avg `-0.0625` n `21`; unknown avg `2.5809` n `1196`
- 24h: commodity avg `1.2022` n `13`; crypto_alt avg `0.1088` n `240`; crypto_major avg `-0.0072` n `8`; equity avg `1.344` n `168`; fx avg `0.0951` n `6`; index avg `0.1546` n `27`; metal avg `-0.0145` n `21`; unknown avg `1.3692` n `1072`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0578`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0544`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0537`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0536`, n `668`, weak_sample_signal

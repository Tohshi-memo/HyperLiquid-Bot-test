# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T15:22:36.991655+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.83` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.2487` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0301` n `13`; crypto_alt avg `-0.214` n `240`; crypto_major avg `-0.1319` n `8`; equity avg `-0.0413` n `212`; fx avg `-0.0014` n `6`; index avg `-0.0022` n `27`; metal avg `-0.0043` n `21`; unknown avg `-0.0976` n `1558`
- 1h: commodity avg `0.1668` n `13`; crypto_alt avg `-0.3567` n `240`; crypto_major avg `-0.3657` n `8`; equity avg `-0.1804` n `212`; fx avg `-0.0062` n `6`; index avg `-0.0295` n `27`; metal avg `-0.0461` n `21`; unknown avg `2.2195` n `1532`
- 4h: commodity avg `0.4135` n `13`; crypto_alt avg `-0.8237` n `240`; crypto_major avg `-1.2997` n `8`; equity avg `-0.4865` n `212`; fx avg `-0.0259` n `6`; index avg `-0.051` n `27`; metal avg `-0.0829` n `21`; unknown avg `10.5217` n `1502`
- 24h: commodity avg `3.177` n `13`; crypto_alt avg `-5.5739` n `240`; crypto_major avg `-5.1981` n `8`; equity avg `-2.5852` n `212`; fx avg `-0.0594` n `6`; index avg `-0.3489` n `27`; metal avg `-0.2418` n `21`; unknown avg `84.3373` n `1055`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3314`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.2033`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1995`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1922`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1753`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1483`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1478`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1062`, n `668`, weak_sample_signal

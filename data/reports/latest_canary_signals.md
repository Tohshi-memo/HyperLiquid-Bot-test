# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T19:52:41.307140+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2373` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0269` n `13`; crypto_alt avg `0.1` n `240`; crypto_major avg `0.0326` n `8`; equity avg `0.0703` n `206`; fx avg `0.0006` n `6`; index avg `0.0081` n `27`; metal avg `0.0436` n `21`; unknown avg `2.0244` n `1480`
- 1h: commodity avg `-0.0718` n `13`; crypto_alt avg `-0.2102` n `240`; crypto_major avg `-0.2964` n `8`; equity avg `-0.2323` n `206`; fx avg `-0.0092` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0611` n `21`; unknown avg `9.8144` n `1430`
- 4h: commodity avg `-0.4716` n `13`; crypto_alt avg `-0.7089` n `240`; crypto_major avg `-1.2935` n `8`; equity avg `-0.9962` n `206`; fx avg `-0.1129` n `6`; index avg `-0.0562` n `27`; metal avg `-0.2586` n `21`; unknown avg `30.6211` n `1336`
- 24h: commodity avg `-0.3792` n `13`; crypto_alt avg `0.2743` n `240`; crypto_major avg `-1.9101` n `8`; equity avg `-0.9634` n `206`; fx avg `-0.189` n `6`; index avg `-0.0846` n `27`; metal avg `-0.2867` n `21`; unknown avg `1.5836` n `1116`

## Correlations

- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1383`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1365`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1251`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal

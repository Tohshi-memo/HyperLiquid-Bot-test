# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T11:07:27.037286+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0475` n `13`; crypto_alt avg `0.2554` n `240`; crypto_major avg `0.174` n `8`; equity avg `0.0787` n `168`; fx avg `0.0045` n `6`; index avg `0.0151` n `27`; metal avg `-0.0241` n `21`; unknown avg `0.211` n `1213`
- 1h: commodity avg `-0.0372` n `13`; crypto_alt avg `0.3793` n `240`; crypto_major avg `-0.0072` n `8`; equity avg `0.0251` n `168`; fx avg `-0.0173` n `6`; index avg `0.0115` n `27`; metal avg `0.0332` n `21`; unknown avg `0.5054` n `1213`
- 4h: commodity avg `0.2157` n `13`; crypto_alt avg `0.1741` n `240`; crypto_major avg `-0.2786` n `8`; equity avg `-0.1958` n `168`; fx avg `0.076` n `6`; index avg `-0.0253` n `27`; metal avg `0.2278` n `21`; unknown avg `0.4841` n `1195`
- 24h: commodity avg `1.3633` n `13`; crypto_alt avg `-1.4018` n `240`; crypto_major avg `-2.1795` n `8`; equity avg `-1.2034` n `168`; fx avg `0.0146` n `6`; index avg `-0.0738` n `27`; metal avg `-0.1831` n `21`; unknown avg `4.1568` n `1096`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0504`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0503`, n `668`, weak_sample_signal

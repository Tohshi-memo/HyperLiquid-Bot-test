# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T17:52:26.700757+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.89` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0195` n `13`; crypto_alt avg `0.4289` n `240`; crypto_major avg `0.4131` n `8`; equity avg `0.1257` n `212`; fx avg `0.002` n `6`; index avg `0.0131` n `27`; metal avg `0.0189` n `21`; unknown avg `2.405` n `1534`
- 1h: commodity avg `-0.2963` n `13`; crypto_alt avg `1.3332` n `240`; crypto_major avg `1.2098` n `8`; equity avg `0.3435` n `212`; fx avg `0.0017` n `6`; index avg `0.0334` n `27`; metal avg `0.0683` n `21`; unknown avg `10.5958` n `1512`
- 4h: commodity avg `-0.4672` n `13`; crypto_alt avg `0.4953` n `240`; crypto_major avg `0.3044` n `8`; equity avg `-0.0733` n `212`; fx avg `-0.0009` n `6`; index avg `-0.0293` n `27`; metal avg `-0.0482` n `21`; unknown avg `5.3715` n `1486`
- 24h: commodity avg `2.3553` n `13`; crypto_alt avg `-4.7888` n `240`; crypto_major avg `-4.3742` n `8`; equity avg `-2.2458` n `212`; fx avg `-0.0518` n `6`; index avg `-0.3233` n `27`; metal avg `-0.2038` n `21`; unknown avg `1.5764` n `1039`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2374`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1777`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1559`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1432`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1422`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1382`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1337`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal

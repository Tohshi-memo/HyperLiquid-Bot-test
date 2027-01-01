# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T17:07:44.372417+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0107` n `13`; crypto_alt avg `0.3445` n `240`; crypto_major avg `0.5458` n `8`; equity avg `0.0862` n `212`; fx avg `-0.0042` n `6`; index avg `0.007` n `27`; metal avg `0.0082` n `21`; unknown avg `3.4603` n `1479`
- 1h: commodity avg `0.019` n `13`; crypto_alt avg `0.642` n `240`; crypto_major avg `0.573` n `8`; equity avg `-0.0134` n `212`; fx avg `0.0015` n `6`; index avg `0.0092` n `27`; metal avg `0.0096` n `21`; unknown avg `3.6321` n `1481`
- 4h: commodity avg `-0.0226` n `13`; crypto_alt avg `0.4548` n `240`; crypto_major avg `0.3744` n `8`; equity avg `-0.0828` n `212`; fx avg `0.013` n `6`; index avg `-0.0339` n `27`; metal avg `0.0271` n `21`; unknown avg `7.7603` n `1459`
- 24h: commodity avg `-0.0498` n `13`; crypto_alt avg `2.957` n `240`; crypto_major avg `2.0558` n `8`; equity avg `0.4797` n `212`; fx avg `0.0295` n `6`; index avg `0.0222` n `27`; metal avg `-0.1067` n `21`; unknown avg `0.3863` n `1058`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1503`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1431`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1409`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1385`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1221`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T17:22:30.391496+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.5337` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0262` n `13`; crypto_alt avg `-0.3859` n `240`; crypto_major avg `-0.3913` n `8`; equity avg `-0.0668` n `168`; fx avg `-0.0136` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0139` n `21`; unknown avg `0.2642` n `1265`
- 1h: commodity avg `-0.0862` n `13`; crypto_alt avg `0.1907` n `240`; crypto_major avg `-0.0886` n `8`; equity avg `0.4794` n `168`; fx avg `-0.0107` n `6`; index avg `0.04` n `27`; metal avg `0.0037` n `21`; unknown avg `5.1761` n `1259`
- 4h: commodity avg `-0.1913` n `13`; crypto_alt avg `-0.2628` n `240`; crypto_major avg `-0.5949` n `8`; equity avg `0.9388` n `168`; fx avg `-0.095` n `6`; index avg `0.0212` n `27`; metal avg `0.2072` n `21`; unknown avg `12.8474` n `1239`
- 24h: commodity avg `0.0353` n `13`; crypto_alt avg `-0.6499` n `240`; crypto_major avg `-1.2365` n `8`; equity avg `-0.4185` n `168`; fx avg `-0.039` n `6`; index avg `-0.0007` n `27`; metal avg `0.6881` n `21`; unknown avg `5.5984` n `1104`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.055`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0526`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0468`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T23:38:17.217288+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0003` n `13`; crypto_alt avg `0.1029` n `240`; crypto_major avg `0.107` n `8`; equity avg `0.12` n `170`; fx avg `-0.0007` n `6`; index avg `0.0082` n `27`; metal avg `0.0023` n `21`; unknown avg `0.6122` n `1279`
- 1h: commodity avg `-0.0156` n `13`; crypto_alt avg `0.0839` n `240`; crypto_major avg `0.1477` n `8`; equity avg `0.1363` n `170`; fx avg `0.0084` n `6`; index avg `0.0166` n `27`; metal avg `-0.0063` n `21`; unknown avg `-0.2112` n `1243`
- 4h: commodity avg `0.0505` n `13`; crypto_alt avg `0.2017` n `240`; crypto_major avg `0.4629` n `8`; equity avg `0.7217` n `170`; fx avg `0.0311` n `6`; index avg `0.003` n `27`; metal avg `0.0274` n `21`; unknown avg `181.3008` n `1061`
- 24h: commodity avg `-0.0256` n `13`; crypto_alt avg `2.141` n `240`; crypto_major avg `3.0435` n `8`; equity avg `3.2336` n `170`; fx avg `-0.0042` n `6`; index avg `0.2476` n `27`; metal avg `-0.1455` n `21`; unknown avg `196.8119` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal

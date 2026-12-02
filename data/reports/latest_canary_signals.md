# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T14:37:50.140832+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1189` n `13`; crypto_alt avg `0.219` n `240`; crypto_major avg `0.1654` n `8`; equity avg `0.223` n `168`; fx avg `-0.0061` n `6`; index avg `-0.0168` n `27`; metal avg `0.0043` n `21`; unknown avg `0.841` n `1265`
- 1h: commodity avg `0.1861` n `13`; crypto_alt avg `-0.0566` n `240`; crypto_major avg `-0.3346` n `8`; equity avg `-0.0059` n `168`; fx avg `-0.0209` n `6`; index avg `-0.0383` n `27`; metal avg `-0.026` n `21`; unknown avg `4.9015` n `1259`
- 4h: commodity avg `0.0035` n `13`; crypto_alt avg `0.6134` n `240`; crypto_major avg `0.0912` n `8`; equity avg `1.0406` n `168`; fx avg `-0.0485` n `6`; index avg `0.0593` n `27`; metal avg `0.4533` n `21`; unknown avg `169.8132` n `1205`
- 24h: commodity avg `0.3087` n `13`; crypto_alt avg `0.2644` n `240`; crypto_major avg `-0.9113` n `8`; equity avg `0.9553` n `168`; fx avg `0.0287` n `6`; index avg `0.0804` n `27`; metal avg `0.574` n `21`; unknown avg `4.7228` n `1100`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0645`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0532`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0497`, n `668`, weak_sample_signal

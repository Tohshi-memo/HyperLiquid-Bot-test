# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T08:07:26.228157+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0428` n `13`; crypto_alt avg `-0.0474` n `240`; crypto_major avg `-0.1684` n `8`; equity avg `-0.0327` n `169`; fx avg `0.0019` n `6`; index avg `-0.0007` n `27`; metal avg `-0.011` n `21`; unknown avg `-0.0958` n `1229`
- 1h: commodity avg `-0.0124` n `13`; crypto_alt avg `0.0988` n `240`; crypto_major avg `-0.1112` n `8`; equity avg `-0.0179` n `169`; fx avg `-0.0109` n `6`; index avg `0.0046` n `27`; metal avg `-0.0309` n `21`; unknown avg `6.3454` n `1235`
- 4h: commodity avg `0.0394` n `13`; crypto_alt avg `0.6867` n `240`; crypto_major avg `1.2122` n `8`; equity avg `0.0921` n `169`; fx avg `-0.017` n `6`; index avg `-0.0016` n `27`; metal avg `-0.0601` n `21`; unknown avg `-0.1699` n `1200`
- 24h: commodity avg `-0.6257` n `13`; crypto_alt avg `-10.0793` n `240`; crypto_major avg `-9.9796` n `8`; equity avg `-0.6544` n `169`; fx avg `-0.0301` n `6`; index avg `-0.0736` n `27`; metal avg `1.1542` n `21`; unknown avg `1.2489` n `1019`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal

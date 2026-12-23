# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T19:07:31.715549+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0164` n `13`; crypto_alt avg `-0.0371` n `240`; crypto_major avg `0.083` n `8`; equity avg `0.1091` n `196`; fx avg `0.0084` n `6`; index avg `0.0109` n `27`; metal avg `0.0262` n `21`; unknown avg `1.2288` n `1342`
- 1h: commodity avg `-0.175` n `13`; crypto_alt avg `0.4107` n `240`; crypto_major avg `0.5489` n `8`; equity avg `0.2648` n `196`; fx avg `0.0071` n `6`; index avg `0.0258` n `27`; metal avg `0.037` n `21`; unknown avg `3.0245` n `1348`
- 4h: commodity avg `-0.0076` n `13`; crypto_alt avg `1.1972` n `240`; crypto_major avg `1.7263` n `8`; equity avg `0.8752` n `196`; fx avg `-0.005` n `6`; index avg `0.0586` n `27`; metal avg `0.285` n `21`; unknown avg `3.1853` n `1330`
- 24h: commodity avg `-0.8622` n `13`; crypto_alt avg `3.0539` n `240`; crypto_major avg `3.4836` n `8`; equity avg `1.2383` n `194`; fx avg `-0.0758` n `6`; index avg `0.1283` n `27`; metal avg `0.2927` n `21`; unknown avg `5.3152` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1635`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0986`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0671`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal

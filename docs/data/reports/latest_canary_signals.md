# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T21:52:26.278798+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0156` n `13`; crypto_alt avg `0.0171` n `240`; crypto_major avg `-0.0078` n `8`; equity avg `0.0204` n `170`; fx avg `-0.0011` n `6`; index avg `0.0034` n `27`; metal avg `0.0` n `21`; unknown avg `0.3267` n `1278`
- 1h: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.2204` n `240`; crypto_major avg `-0.1079` n `8`; equity avg `0.042` n `170`; fx avg `0.0117` n `6`; index avg `-0.0041` n `27`; metal avg `0.0227` n `21`; unknown avg `1.9606` n `1222`
- 4h: commodity avg `0.1045` n `13`; crypto_alt avg `1.243` n `240`; crypto_major avg `1.6042` n `8`; equity avg `1.9413` n `170`; fx avg `0.0144` n `6`; index avg `0.1834` n `27`; metal avg `0.3214` n `21`; unknown avg `4.294` n `1210`
- 24h: commodity avg `0.8039` n `13`; crypto_alt avg `-0.7503` n `240`; crypto_major avg `-2.4055` n `8`; equity avg `3.3921` n `170`; fx avg `-0.005` n `6`; index avg `0.3588` n `27`; metal avg `-0.2918` n `21`; unknown avg `3.0599` n `1133`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0592`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0554`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0527`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.048`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0451`, n `668`, weak_sample_signal

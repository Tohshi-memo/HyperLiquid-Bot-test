# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T21:22:26.279549+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0079` n `13`; crypto_alt avg `-0.1698` n `240`; crypto_major avg `0.0024` n `8`; equity avg `0.1045` n `170`; fx avg `-0.0083` n `6`; index avg `0.0079` n `27`; metal avg `0.0321` n `21`; unknown avg `3.0236` n `1280`
- 1h: commodity avg `0.0213` n `13`; crypto_alt avg `0.0073` n `240`; crypto_major avg `-0.1535` n `8`; equity avg `0.0005` n `170`; fx avg `0.0138` n `6`; index avg `-0.0118` n `27`; metal avg `0.0565` n `21`; unknown avg `2.0299` n `1224`
- 4h: commodity avg `0.1991` n `13`; crypto_alt avg `0.9876` n `240`; crypto_major avg `1.2187` n `8`; equity avg `1.9744` n `170`; fx avg `-0.0109` n `6`; index avg `0.1984` n `27`; metal avg `0.3258` n `21`; unknown avg `3.9834` n `1210`
- 24h: commodity avg `0.8581` n `13`; crypto_alt avg `-1.0034` n `240`; crypto_major avg `-2.6601` n `8`; equity avg `3.1716` n `170`; fx avg `-0.0236` n `6`; index avg `0.3391` n `27`; metal avg `-0.3176` n `21`; unknown avg `133.4724` n `1147`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.07`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0499`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.048`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0436`, n `668`, weak_sample_signal

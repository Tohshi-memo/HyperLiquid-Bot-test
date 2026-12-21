# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T03:22:32.980753+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0216` n `13`; crypto_alt avg `0.158` n `240`; crypto_major avg `0.1764` n `8`; equity avg `0.2715` n `170`; fx avg `-0.0148` n `6`; index avg `0.0253` n `27`; metal avg `-0.0264` n `21`; unknown avg `-0.0568` n `1285`
- 1h: commodity avg `-0.0948` n `13`; crypto_alt avg `-0.0205` n `240`; crypto_major avg `-0.4764` n `8`; equity avg `0.5836` n `170`; fx avg `-0.0173` n `6`; index avg `0.0658` n `27`; metal avg `-0.1373` n `21`; unknown avg `0.5195` n `1263`
- 4h: commodity avg `0.0814` n `13`; crypto_alt avg `-0.2245` n `240`; crypto_major avg `-0.498` n `8`; equity avg `0.748` n `170`; fx avg `-0.0539` n `6`; index avg `0.051` n `27`; metal avg `-0.1417` n `21`; unknown avg `0.7935` n `1239`
- 24h: commodity avg `0.0202` n `13`; crypto_alt avg `-1.3403` n `240`; crypto_major avg `-0.4205` n `8`; equity avg `0.705` n `170`; fx avg `-0.1053` n `6`; index avg `0.0729` n `27`; metal avg `0.0464` n `21`; unknown avg `1.2236` n `986`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal

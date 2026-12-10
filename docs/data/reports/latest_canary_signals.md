# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T17:22:42.009167+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.16` n `13`; crypto_alt avg `-0.0585` n `240`; crypto_major avg `-0.0481` n `8`; equity avg `-0.0083` n `169`; fx avg `-0.0108` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0266` n `21`; unknown avg `0.7143` n `1260`
- 1h: commodity avg `0.0976` n `13`; crypto_alt avg `-0.3082` n `240`; crypto_major avg `-0.1305` n `8`; equity avg `-0.1481` n `169`; fx avg `0.016` n `6`; index avg `-0.031` n `27`; metal avg `-0.0447` n `21`; unknown avg `0.4016` n `1260`
- 4h: commodity avg `0.1165` n `13`; crypto_alt avg `-0.888` n `240`; crypto_major avg `-1.1936` n `8`; equity avg `-1.7388` n `169`; fx avg `-0.0335` n `6`; index avg `-0.2457` n `27`; metal avg `-0.632` n `21`; unknown avg `386.4637` n `1244`
- 24h: commodity avg `0.2041` n `13`; crypto_alt avg `-0.7387` n `240`; crypto_major avg `-2.7024` n `8`; equity avg `-1.622` n `169`; fx avg `-0.0667` n `6`; index avg `-0.2567` n `27`; metal avg `-0.6001` n `21`; unknown avg `76.2547` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1632`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1365`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1235`, n `669`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0924`, n `669`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0843`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0728`, n `669`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0641`, n `669`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0638`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0619`, n `669`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0545`, n `669`, weak_sample_signal

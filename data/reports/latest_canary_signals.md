# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T21:52:33.731855+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0087` n `13`; crypto_alt avg `0.0654` n `240`; crypto_major avg `0.3263` n `8`; equity avg `-0.0583` n `188`; fx avg `0.0022` n `6`; index avg `-0.0016` n `27`; metal avg `0.0314` n `21`; unknown avg `1.5018` n `1290`
- 1h: commodity avg `0.0215` n `13`; crypto_alt avg `0.3833` n `240`; crypto_major avg `0.7393` n `8`; equity avg `0.2925` n `188`; fx avg `0.0068` n `6`; index avg `0.0307` n `27`; metal avg `0.0362` n `21`; unknown avg `2.3588` n `1118`
- 4h: commodity avg `0.1117` n `13`; crypto_alt avg `0.1181` n `240`; crypto_major avg `-0.1268` n `8`; equity avg `0.0816` n `188`; fx avg `0.0105` n `6`; index avg `0.0522` n `27`; metal avg `0.0084` n `21`; unknown avg `2.5754` n `1100`
- 24h: commodity avg `0.3057` n `13`; crypto_alt avg `-2.902` n `240`; crypto_major avg `-2.6558` n `8`; equity avg `0.1958` n `187`; fx avg `-0.1141` n `6`; index avg `0.0461` n `27`; metal avg `-0.2021` n `21`; unknown avg `0.422` n `834`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0722`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T00:37:46.023650+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0152` n `13`; crypto_alt avg `0.0392` n `240`; crypto_major avg `0.0194` n `8`; equity avg `-0.0053` n `188`; fx avg `0.0116` n `6`; index avg `-0.0009` n `27`; metal avg `-0.0179` n `21`; unknown avg `0.023` n `1294`
- 1h: commodity avg `0.0258` n `13`; crypto_alt avg `-0.2378` n `240`; crypto_major avg `-0.019` n `8`; equity avg `-0.2705` n `188`; fx avg `0.0315` n `6`; index avg `-0.0382` n `27`; metal avg `-0.015` n `21`; unknown avg `0.2269` n `1262`
- 4h: commodity avg `0.0393` n `13`; crypto_alt avg `0.1569` n `240`; crypto_major avg `0.9613` n `8`; equity avg `0.1136` n `188`; fx avg `0.0325` n `6`; index avg `0.0081` n `27`; metal avg `0.0624` n `21`; unknown avg `292.4507` n `1080`
- 24h: commodity avg `0.3899` n `13`; crypto_alt avg `-2.6787` n `240`; crypto_major avg `-2.0956` n `8`; equity avg `0.1151` n `187`; fx avg `-0.0236` n `6`; index avg `0.0277` n `27`; metal avg `-0.5158` n `21`; unknown avg `0.6249` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal

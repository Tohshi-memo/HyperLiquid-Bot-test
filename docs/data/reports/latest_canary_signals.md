# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T17:22:31.444032+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0015` n `13`; crypto_alt avg `0.0314` n `240`; crypto_major avg `0.051` n `8`; equity avg `0.1069` n `206`; fx avg `0.0013` n `6`; index avg `-0.0006` n `27`; metal avg `-0.0026` n `21`; unknown avg `2.5314` n `1373`
- 1h: commodity avg `0.0019` n `13`; crypto_alt avg `0.0132` n `240`; crypto_major avg `-0.0076` n `8`; equity avg `-0.0446` n `203`; fx avg `0.0016` n `6`; index avg `0.0006` n `27`; metal avg `-0.0032` n `21`; unknown avg `0.2087` n `1345`
- 4h: commodity avg `0.0128` n `13`; crypto_alt avg `-0.2624` n `240`; crypto_major avg `-0.0021` n `8`; equity avg `0.0924` n `203`; fx avg `0.0224` n `6`; index avg `-0.0128` n `27`; metal avg `0.0013` n `21`; unknown avg `-0.1612` n `1325`
- 24h: commodity avg `-0.1531` n `13`; crypto_alt avg `-0.1776` n `240`; crypto_major avg `-0.2066` n `8`; equity avg `-0.0374` n `203`; fx avg `0.0469` n `6`; index avg `-0.0` n `27`; metal avg `-0.0192` n `21`; unknown avg `108.5513` n `1031`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.07`, n `668`, weak_sample_signal

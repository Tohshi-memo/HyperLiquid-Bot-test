# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T19:37:32.293475+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0751` n `13`; crypto_alt avg `0.0482` n `240`; crypto_major avg `0.1373` n `8`; equity avg `0.0706` n `188`; fx avg `0.0003` n `6`; index avg `0.0089` n `27`; metal avg `0.0251` n `21`; unknown avg `229.618` n `1370`
- 1h: commodity avg `0.0201` n `13`; crypto_alt avg `0.1627` n `240`; crypto_major avg `0.2401` n `8`; equity avg `0.3677` n `188`; fx avg `0.0043` n `6`; index avg `0.0277` n `27`; metal avg `0.0889` n `21`; unknown avg `2.5476` n `1344`
- 4h: commodity avg `-0.0555` n `13`; crypto_alt avg `-0.5105` n `240`; crypto_major avg `-0.1565` n `8`; equity avg `0.014` n `188`; fx avg `-0.0033` n `6`; index avg `0.0204` n `27`; metal avg `-0.1709` n `21`; unknown avg `0.4132` n `1330`
- 24h: commodity avg `0.8964` n `13`; crypto_alt avg `-0.7487` n `240`; crypto_major avg `0.3453` n `8`; equity avg `-2.2891` n `188`; fx avg `0.0778` n `6`; index avg `-0.187` n `27`; metal avg `-0.2513` n `21`; unknown avg `0.5896` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1289`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1205`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal

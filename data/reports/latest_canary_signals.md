# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T18:22:43.075311+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0105` n `13`; crypto_alt avg `-0.0698` n `240`; crypto_major avg `-0.0173` n `8`; equity avg `-0.0278` n `170`; fx avg `0.0` n `6`; index avg `-0.0043` n `27`; metal avg `-0.001` n `21`; unknown avg `-0.4425` n `1283`
- 1h: commodity avg `-0.0107` n `13`; crypto_alt avg `-0.1859` n `240`; crypto_major avg `-0.0031` n `8`; equity avg `-0.019` n `170`; fx avg `-0.0013` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0002` n `21`; unknown avg `-0.4437` n `1261`
- 4h: commodity avg `-0.006` n `13`; crypto_alt avg `-0.7874` n `240`; crypto_major avg `-0.0587` n `8`; equity avg `-0.0111` n `170`; fx avg `0.0149` n `6`; index avg `0.0044` n `27`; metal avg `-0.0076` n `21`; unknown avg `-0.221` n `1225`
- 24h: commodity avg `0.049` n `13`; crypto_alt avg `-0.8682` n `240`; crypto_major avg `0.3344` n `8`; equity avg `-0.3223` n `170`; fx avg `-0.0014` n `6`; index avg `-0.0149` n `27`; metal avg `-0.0011` n `21`; unknown avg `4.5786` n `1000`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0524`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0507`, n `668`, weak_sample_signal

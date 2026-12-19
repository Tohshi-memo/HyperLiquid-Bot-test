# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T12:37:34.716822+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0066` n `13`; crypto_alt avg `0.0035` n `240`; crypto_major avg `-0.0982` n `8`; equity avg `-0.0152` n `170`; fx avg `0.0` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0033` n `21`; unknown avg `0.1929` n `1286`
- 1h: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.2284` n `240`; crypto_major avg `-0.4019` n `8`; equity avg `-0.0412` n `170`; fx avg `0.0008` n `6`; index avg `-0.0023` n `27`; metal avg `0.0001` n `21`; unknown avg `0.1681` n `1256`
- 4h: commodity avg `-0.0118` n `13`; crypto_alt avg `-0.4417` n `240`; crypto_major avg `-0.4453` n `8`; equity avg `-0.0861` n `170`; fx avg `-0.004` n `6`; index avg `-0.0126` n `27`; metal avg `-0.0049` n `21`; unknown avg `4.3635` n `1186`
- 24h: commodity avg `0.078` n `13`; crypto_alt avg `4.0262` n `240`; crypto_major avg `5.4238` n `8`; equity avg `2.7383` n `170`; fx avg `-0.0795` n `6`; index avg `0.1943` n `27`; metal avg `0.2164` n `21`; unknown avg `8.3804` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T05:22:33.841102+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0054` n `13`; crypto_alt avg `0.0261` n `240`; crypto_major avg `-0.0083` n `8`; equity avg `0.0782` n `170`; fx avg `-0.0028` n `6`; index avg `0.0192` n `27`; metal avg `0.0541` n `21`; unknown avg `11.7769` n `1278`
- 1h: commodity avg `-0.0116` n `13`; crypto_alt avg `0.2759` n `240`; crypto_major avg `0.0126` n `8`; equity avg `0.1564` n `170`; fx avg `-0.0182` n `6`; index avg `0.0168` n `27`; metal avg `0.0266` n `21`; unknown avg `4.0709` n `1256`
- 4h: commodity avg `0.3269` n `13`; crypto_alt avg `2.0352` n `240`; crypto_major avg `1.0791` n `8`; equity avg `1.0766` n `170`; fx avg `-0.0213` n `6`; index avg `0.0806` n `27`; metal avg `0.3413` n `21`; unknown avg `0.8626` n `1230`
- 24h: commodity avg `1.0531` n `13`; crypto_alt avg `1.2289` n `240`; crypto_major avg `0.0873` n `8`; equity avg `2.7531` n `170`; fx avg `-0.127` n `6`; index avg `0.2059` n `27`; metal avg `0.1225` n `21`; unknown avg `1.6032` n `1081`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0601`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0449`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0418`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0318`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0306`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T14:07:26.890386+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.2129` n `13`; crypto_alt avg `-0.0242` n `239`; crypto_major avg `0.1486` n `8`; equity avg `-0.0962` n `168`; fx avg `-0.0079` n `6`; index avg `-0.0113` n `27`; metal avg `-0.0592` n `21`; unknown avg `0.0877` n `1253`
- 1h: commodity avg `0.413` n `13`; crypto_alt avg `-0.6249` n `239`; crypto_major avg `-0.5945` n `8`; equity avg `-0.4639` n `168`; fx avg `-0.0328` n `6`; index avg `-0.0407` n `27`; metal avg `-0.2173` n `21`; unknown avg `1.6951` n `1259`
- 4h: commodity avg `0.7755` n `13`; crypto_alt avg `-0.347` n `239`; crypto_major avg `-0.2214` n `8`; equity avg `0.1845` n `168`; fx avg `-0.0736` n `6`; index avg `0.0006` n `27`; metal avg `-0.0917` n `21`; unknown avg `1.7388` n `1249`
- 24h: commodity avg `0.715` n `13`; crypto_alt avg `3.1068` n `239`; crypto_major avg `3.4068` n `8`; equity avg `3.5054` n `168`; fx avg `0.0255` n `6`; index avg `0.2329` n `27`; metal avg `0.2232` n `21`; unknown avg `44.4499` n `1117`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0509`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0475`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0446`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0433`, n `668`, weak_sample_signal

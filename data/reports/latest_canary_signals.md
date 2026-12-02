# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T03:52:25.998294+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0066` n `13`; crypto_alt avg `0.2733` n `240`; crypto_major avg `0.3677` n `8`; equity avg `0.2767` n `168`; fx avg `0.0076` n `6`; index avg `0.0205` n `27`; metal avg `0.1114` n `21`; unknown avg `22.5594` n `1266`
- 1h: commodity avg `0.0143` n `13`; crypto_alt avg `-0.0725` n `240`; crypto_major avg `-0.0174` n `8`; equity avg `-0.059` n `168`; fx avg `0.025` n `6`; index avg `-0.033` n `27`; metal avg `0.0903` n `21`; unknown avg `0.0241` n `1256`
- 4h: commodity avg `0.1246` n `13`; crypto_alt avg `-0.3315` n `240`; crypto_major avg `-0.1494` n `8`; equity avg `-0.8185` n `168`; fx avg `-0.0085` n `6`; index avg `-0.0476` n `27`; metal avg `-0.0613` n `21`; unknown avg `133.8806` n `1248`
- 24h: commodity avg `1.0251` n `13`; crypto_alt avg `-1.6762` n `240`; crypto_major avg `-1.4998` n `8`; equity avg `0.3176` n `168`; fx avg `0.0497` n `6`; index avg `0.0516` n `27`; metal avg `-0.1906` n `21`; unknown avg `185.5015` n `1106`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0486`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0448`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0436`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0434`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0433`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0428`, n `668`, weak_sample_signal

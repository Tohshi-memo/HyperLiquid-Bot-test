# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T22:07:40.429892+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0126` n `13`; crypto_alt avg `0.4831` n `240`; crypto_major avg `0.6684` n `8`; equity avg `-0.0128` n `170`; fx avg `0.0343` n `6`; index avg `-0.0199` n `27`; metal avg `0.0023` n `21`; unknown avg `1.13` n `1259`
- 1h: commodity avg `0.003` n `13`; crypto_alt avg `0.8004` n `240`; crypto_major avg `1.1364` n `8`; equity avg `0.0344` n `170`; fx avg `0.0382` n `6`; index avg `-0.0276` n `27`; metal avg `0.0601` n `21`; unknown avg `-0.1234` n `1255`
- 4h: commodity avg `-0.0592` n `13`; crypto_alt avg `0.5053` n `240`; crypto_major avg `1.1064` n `8`; equity avg `0.691` n `170`; fx avg `0.0381` n `6`; index avg `0.0042` n `27`; metal avg `0.0068` n `21`; unknown avg `2.2675` n `1063`
- 24h: commodity avg `-0.0657` n `13`; crypto_alt avg `0.8158` n `240`; crypto_major avg `1.2132` n `8`; equity avg `1.9698` n `170`; fx avg `-0.0101` n `6`; index avg `0.0948` n `27`; metal avg `-0.1623` n `21`; unknown avg `-0.1507` n `963`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal

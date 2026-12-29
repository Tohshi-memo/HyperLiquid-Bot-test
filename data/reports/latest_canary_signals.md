# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T14:22:35.815950+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0122` n `13`; crypto_alt avg `0.0783` n `240`; crypto_major avg `0.0416` n `8`; equity avg `0.0211` n `206`; fx avg `0.0062` n `6`; index avg `0.0045` n `27`; metal avg `0.0344` n `21`; unknown avg `0.1328` n `1410`
- 1h: commodity avg `0.1113` n `13`; crypto_alt avg `-0.3229` n `240`; crypto_major avg `-0.0452` n `8`; equity avg `-0.0213` n `206`; fx avg `0.0321` n `6`; index avg `-0.0065` n `27`; metal avg `-0.038` n `21`; unknown avg `0.2793` n `1384`
- 4h: commodity avg `-0.2388` n `13`; crypto_alt avg `-0.3988` n `240`; crypto_major avg `-0.7439` n `8`; equity avg `0.02` n `206`; fx avg `0.0192` n `6`; index avg `-0.0038` n `27`; metal avg `-0.3182` n `21`; unknown avg `1.7182` n `1363`
- 24h: commodity avg `-0.2957` n `13`; crypto_alt avg `0.9419` n `240`; crypto_major avg `-0.3144` n `8`; equity avg `1.1848` n `206`; fx avg `-0.0655` n `6`; index avg `0.0955` n `27`; metal avg `0.1822` n `21`; unknown avg `6.5688` n `1102`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1308`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1062`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
